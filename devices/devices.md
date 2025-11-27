---
title: Devices
layout: page
nav_order: 7
---
# Devices

For software, the UART hardware manifests as a set of memory-mapped control registers. Loading and storing values at these addresses interacts with the device hardware rather than with RAM. As seen in memlayout.h: 21, UART0 is defined as `0x10000000L`, while the UART control registers and operations on them are defined in uart.c.

## uart.c

This file implements the driver for the 16550A UART. Since we know the UART control registers are mapped into memory, we can read their values by accessing memory:

```c
#define Reg(reg) ((volatile unsigned char *)(UART0 + (reg)))
```

`UART0` is the UART starting address defined in memlayout.h, and `reg` is the register's offset relative to `UART0`—their definitions will be seen later. `UART0 + (reg)` yields the register's address. For this address, we use `volatile unsigned char *` to declare it. Why `volatile`? Similar to registers defined in riscv.h, we instruct the compiler not to optimize or reorder this instruction. Otherwise, erroneous behavior may occur, such as data being cached in CPU registers instead of being read directly from memory. Why `unsigned char *`? Because UART registers are 8 bits in size, and `unsigned` prevents sign extension during reading.

Next is a definition of register offsets and masks, http://byterunner.com/16550.html给出了它们的spec:
![dev_r](dev_r.png)
```c
#define ReadReg(reg) (*(Reg(reg)))
#define WriteReg(reg, v) (*(Reg(reg)) = (v))
```
`ReadReg` dereferences the memory address corresponding to the register, while `WriteReg` assigns a value to the dereferenced address. Note this isn't a simple dereference. For instance, when `ReadReg` operates on register RHR, the UART removes the byte from its internal receive FIFO. When the FIFO is empty, it automatically clears the `LSR_RX_READY` bit in the LSR register. Similarly, when `WriteReg` operates on the THR register, the written byte is automatically stored in the UART's internal FIFO. We'll see how these mechanisms are applied in subsequent functions.

`uartinit()` initializes the UART. It is called by `consoleinit()`, which is the first initialization performed by `main()`.

First, `WriteReg(IER, 0x00)` disables interrupts. Why `0x00`? The reason is evident from the spec:
![dev_ier](dev_ier.png)
1 enables, 0 disables. The meaning of subsequent register bits can also be found in the spec. The entire function configures the UART to generate a receive interrupt upon receiving each input byte and a transmit complete interrupt upon completing the output of each byte.


```c
void
uartwrite(char buf[], int n)
{
  acquire(&tx_lock);

  int i = 0;
  while(i < n){
    while(tx_busy != 0){
      // wait for a UART transmit-complete interrupt
      // to set tx_busy to 0.
      sleep(&tx_chan, &tx_lock);
    }

    WriteReg(THR, buf[i]);
    i += 1;
    tx_busy = 1;
  }

  release(&tx_lock);
}
```
We will write the data into the THR register (transmit holding register). Since this register is only one byte in size, we must transmit one byte at a time. First, acquire the UART lock since we're performing a write operation on a shared register. Within the function, `i` serves as an index indicating the position of the byte we're transmitting within `buf`. For each byte, we first check whether the UART is busy. If it is, we sleep on `tx_chan` until awakened by `uartintr()` (which we'll analyze later). Then the write operation is executed: `WriteReg(THR, buf[i])` writes `buf[i]` to THR, increments `i` to indicate the next byte, and sets `tx_busy` to 1 to mark it as occupied. After all bytes are transferred, the lock is released.

```c
void
uartputc_sync(int c)
{
  if(panicking == 0)
    push_off();

  if(panicked){
    for(;;)
      ;
  }

  // wait for Transmit Holding Empty to be set in LSR.
  while((ReadReg(LSR) & LSR_TX_IDLE) == 0)
    ;
  WriteReg(THR, c);

  if(panicking == 0)
    pop_off();
}
```

`uartputc_sync()` also writes data to the UART, but it writes only one byte and does not use interrupts. It is used in `sleep()` or other interrupt-unsafe contexts, such as `printf()`. First, `push_off()` disables interrupts. If the system crashes, it enters an infinite loop. Unlike `uartwrite()`, which uses `sleep()`, we employ a `while()` infinite loop here to check if the UART output register is empty. Within the loop, the LSR register (Receiver Line Status Register) is monitored. `LSR_TX_IDLE` indicates the fifth bit of LSR: transmit holding empty, meaning whether THR can accept another character to transmit. When the fifth bit equals 1, it indicates THR is empty and ready for data transmission. At this point, the loop exits, and `WriteReg()` writes the byte to THR. Recalling the explanation of `WriteReg`, when writing to the THR register, the UART's internal FIFO automatically appends this byte. Subsequent `WriteReg` operations will not overwrite the original data.

```c
int
uartgetc(void)
{
  if(ReadReg(LSR) & LSR_RX_READY){
    // input data is ready.
    return ReadReg(RHR);
  } else {
    return -1;
  }
}
```

`uartgetc()` reads a single character from the UART. `ReadReg(LSR) & LSR_RX_READY` indicates bit 0 of the LSR: receive data ready. It returns this data when available for reading, otherwise returns -1. Recalling the explanation of `ReadReg`, when we read the RHR register, the FIFO inside the UART automatically deletes this byte. The next time we perform `ReadReg`, we will read the next byte.

```c
void
uartintr(void)
{
  ReadReg(ISR); // acknowledge the interrupt

  acquire(&tx_lock);
  if(ReadReg(LSR) & LSR_TX_IDLE){
    // UART finished transmitting; wake up sending thread.
    tx_busy = 0;
    wakeup(&tx_chan);
  }
  release(&tx_lock);

  // read and process incoming characters.
  while(1){
    int c = uartgetc();
    if(c == -1)
      break;
    consoleintr(c);
  }
}
```

When the UART transmission completes or data is received, an interrupt is generated. `uartintr()` is used to handle the UART interrupt. First, we lock the UART because `wakeup()` will be used later. When `ReadReg(LSR) & LSR_TX_IDLE` is true, similar to `uartputc_sync()`, it indicates the THR is empty. At this point, we set `tx_busy` to 0 to indicate data can be written, then wake up the data write thread on the `tx_chan` channel. Next, we receive data. For each byte, we read it using `uartgetc()` and then process it with `consoleintr()` (we'll revisit this function later).


## console.c

This file implements various console and UART input/output operations. We will utilize numerous functions from uart.c.

```c
void
consputc(int c)
{
  if(c == BACKSPACE){
    // if the user typed backspace, overwrite with a space.
    uartputc_sync('\b'); uartputc_sync(' '); uartputc_sync('\b');
  } else {
    uartputc_sync(c);
  }
}
```

`consputc()` transmits a byte to the UART. It only calls `uartputc_sync()`, so it can be used with interrupts disabled and is employed within `printf()`. Here, `uartputc_sync()` isn't called directly; instead, the BACKSPACE case is accounted for. Three calls to `uartputc_sync()` are made here, and we'll now explain why. For example, suppose the terminal currently displays:

```
hello|
```

`|` indicates the cursor position. After writing `\b`, the cursor moves left, becoming

```
hell|o
```

Enter another space:

```
hell |
```

Finally, write `\b` to shift left:

```
hell|
```

This successfully deletes one character.

Some might ask: Why doesn't `consputc()` lock when writing to shared resources? This is because locking occurs at a higher level, such as within `printf()`. We'll analyze `printf()` later.

```c
struct {
  struct spinlock lock;

  // input
#define INPUT_BUF_SIZE 128
  char buf[INPUT_BUF_SIZE];
  uint r;  // Read index
  uint w;  // Write index
  uint e;  // Edit index
} cons;
```

`cons` is a console data structure containing the console buffer, read/write position indices, and other elements used to implement Robust IO.

```c
int
consolewrite(int user_src, uint64 src, int n)
{
  char buf[32];
  int i = 0;

  while(i < n){
    int nn = sizeof(buf);
    if(nn > n - i)
      nn = n - i;
    if(either_copyin(buf, user_src, src+i, nn) == -1)
      break;
    uartwrite(buf, nn);
    i += nn;
  }

  return i;
}

```

When the type of `fd` is `FD_DEVICE` in the system call `write()` (file.c: 144), it ultimately reaches `consolewrite()`. This function maintains a 32-byte buffer `buf`. Each time, we take the minimum value between the buffer size and the remaining byte size, use `either_copyin()` to copy data into `buf`, and then call `uartwrite()` to write to the UART. Since `uartwrite()` has its own lock (`tx_lock`), we do not need to acquire a lock for this function.

```c
int
consoleread(int user_dst, uint64 dst, int n)
{
  uint target;
  int c;
  char cbuf;

  target = n;
  acquire(&cons.lock);
  while(n > 0){
    // wait until interrupt handler has put some
    // input into cons.buffer.
    while(cons.r == cons.w){
      if(killed(myproc())){
        release(&cons.lock);
        return -1;
      }
      sleep(&cons.r, &cons.lock);
    }

    c = cons.buf[cons.r++ % INPUT_BUF_SIZE];

    if(c == C('D')){  // end-of-file
      if(n < target){
        // Save ^D for next time, to make sure
        // caller gets a 0-byte result.
        cons.r--;
      }
      break;
    }

    // copy the input byte to the user-space buffer.
    cbuf = c;
    if(either_copyout(user_dst, dst, &cbuf, 1) == -1)
      break;

    dst++;
    --n;

    if(c == '\n'){
      // a whole line has arrived, return to
      // the user-level read().
      break;
    }
  }
  release(&cons.lock);

  return target - n;
}
```

The `consoleread()` function is more complex because we need to handle special characters like Control-D and `\n`. First, we must operate on the shared `cons` structure, so we acquire the console lock `cons.lock`. Next, similar to `piperead()`, we only read when an interrupt writes data into the buffer; otherwise, we sleep on the `cons.r` channel. If the character is Ctrl-D, it indicates we've reached EOF, so we exit the loop. Otherwise, we use `either_copyout()` to copy the data to `dst`. If the character is `\n`, we exit the loop because `consoleread()` only reads one line. Finally, we return the size read: `target - n`.
