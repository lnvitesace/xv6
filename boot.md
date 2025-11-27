---
title: Boot
layout: page
nav_order: 3
---

# Boot

When a RISC-V computer powers on, it performs self-initialization and executes the bootloader stored in read-only memory. The bootloader copies the xv6 kernel into memory at physical address 0x80000000. The kernel is placed at 0x80000000 rather than 0x0 because the address range 0x0:0x80000000 contains I/O devices. It then jumps to entry.S:

## entry.S

```assembly
        # qemu -kernel loads the kernel at 0x80000000
        # and causes each hart (i.e. CPU) to jump there.
        # kernel.ld causes the following code to
        # be placed at 0x80000000.
.section .text
.global _entry
_entry:
        # set up a stack for C.
        # stack0 is declared in start.c,
        # with a 4096-byte stack per CPU.
        # sp = stack0 + ((hartid + 1) * 4096)
        la sp, stack0
        li a0, 1024*4
        csrr a1, mhartid
        addi a1, a1, 1
        mul a0, a0, a1
        add sp, sp, a0
        # jump to start() in start.c
        call start
spin:
        j spin
```

At this point, hardware related to virtual memory is disabled, and virtual addresses correspond directly to physical addresses. entry.S establishes a runtime stack based on `stack0`, defined in start.c: 11:

```c
__attribute__ ((aligned (16))) char stack0[4096 * NCPU];
```

`stack0` is a `char` array sized `4096 * NCPU`. We can see in param.h: 2 that `NCPU` is set to 8, representing the maximum number of CPUs. This means each CPU is allocated a 4096-byte stack. The `__attribute__` is a GCC compiler extension; adding `aligned (16)` aligns the array to a 16-byte boundary. The core assembly instructions in entry.S:

```c
la sp, stack0
li a0, 1024*4
csrr a1, mhartid
addi a1, a1, 1
mul a0, a0, a1
add sp, sp, a0
```

Translated into C:

```c
sp = stack0 + ((hartid + 1) * 4096)
```

For each CPU, these assembly instructions specify its stack top. For example, a CPU with `hartid` = 0 has a `sp` value of `stack0 + 4096`. Since stacks grow downward, the endpoint is `stack0`. For CPU with hartid = 1, its `sp` value is `stack0 + 8192`, with the endpoint at `stack0 + 4096`.

After allocating stacks for each CPU, the startup process can be executed with `call start`. `start()` is a C function defined in start.c.

The entry.S file concludes with an infinite loop. This is because `start()` typically does not return. Should it ever return, it indicates a critical error where the computer might exhibit undefined behavior. To ensure safety, the function instead enters an infinite loop and does nothing.

## start.c

The core is the `start` function. Let's analyze its operations line by line.

```
  unsigned long x = r_mstatus();
  x &= ~MSTATUS_MPP_MASK;
  x |= MSTATUS_MPP_S;
  w_mstatus(x);
```

We encountered `r_mstatus()` in riscv.h; it returns the value of the `mstatus` register. By performing a bitwise AND operation with `~MSTATUS_MPP_MASK`, the two MPP bits are cleared. Then, an OR operation with `MSTATUS_MPP_S` replaces the MPP bits with the value corresponding to Supervisor mode. Finally, the new value is written to the `mstatus` register. This sequence modifies the MPP portion of the `mstatus` register to switch the CPU's previous privilege mode to Supervisor mode (the CPU defaults to Machine mode at startup). Consequently, executing `mret` afterward will transition to Supervisor mode.

```c
  w_mepc((uint64)main);
```

`mepc` is the machine exception program counter, storing the address of the instruction from which the exception returned. `main()` is a function used to start xv6; explicitly casting it to `uint64` yields its address. This line sets the `mepc` value to the address of the `main` function, ensuring that executing `mret` later will jump to the `main()` function.

```c
  w_satp(0);
```

The `satp` register holds the address of the page table. Since the page table is not yet initialized, setting it to 0 disables paging functionality.

```c
	w_medeleg(0xffff);
	w_mideleg(0xffff);
  w_sie(r_sie() | SIE_SEIE | SIE_STIE);
```

The `medeleg` (Machine Exception Delegation) and `mideleg` (Machine Exception Delegation) registers indicate the mode entered when exceptions and interrupts occur, with Machine mode being the default. Setting their values to `0xffff` changes the default mode to Supervisor mode.

The `sie` register (Supervisor Interrupt Enable) determines which interrupts are enabled and which are disabled. Setting its value to the OR operation of `SIE_SEIE` and `SIE_SEIE` enables external and timer interrupts.

```c
  w_pmpaddr0(0x3fffffffffffffull);
  w_pmpcfg0(0xf);
```

`pmpaddr0` (Physical Memory Protection Address Register) and `pmcfg0` (Physical Memory Protection Configuration) determine which memory areas are accessible under specific permissions. We set these values to enable Supervisor mode access to all memory.

```
  timerinit();
```

Requests the clock interrupt. Function definition will be explained later. // TODO

```
  int id = r_mhartid();
  w_tp(id);
```

Stores each CPU's hart id into its `tp` register.

```
  asm volatile(“mret”);
```

Returns from Machine mode. We'll encounter `sret` later, which signifies returning from Supervisor mode. Earlier we set `mepc` to the address of `main()`, so we won't return to entry.S but to `main()`.

In summary, `start()` performs the following tasks:

1. Sets the previous privilege mode to Supervisor for `mret`.
2. Sets the exception program counter to `main()` for `mret`.
3. Temporarily disables paging functionality.
4. Delegates all interrupts and exceptions to the management mode.
5. Configures physical memory protection to allow Supervisor mode access to all physical memory.
6. Requests a clock interrupt.
7. Stores each CPU's hartid in its tp register for cpuid().
8. `mret` switches to Supervisor mode and jumps to `main()`.

## main.c

`main()` is the bootstrap and core function responsible for calling initialization functions for each module. Initially, `main()` only allows the CPU with cpuid=0 to execute all initializations, as these need to run only once. After CPU0 completes all its initialization functions, other CPUs begin their own minor initializations. Here, `started` acts as a lock. Only after CPU0 completes its initialization and sets `started` to 1 can other CPUs begin executing the commands following the `else` statement. Before this, they are trapped in the `while(started == 0)` infinite loop.

Once all initialization is complete, the system enters `scheduler()` to begin scheduling processes.

Specific initializations will be detailed later; here's an overview:

```c
    kinit();         // physical page allocator
    kvminit();       // create kernel page table
    kvminithart();   // turn on paging
```

In vm.c.

```c
    procinit();      // process table
```

In proc.c.

```c
    trapinit();      // trap vectors
    trapinithart();  // install kernel trap vector
```

In trap.c.

```c
    userinit();      // first user process
```

In proc.c.
