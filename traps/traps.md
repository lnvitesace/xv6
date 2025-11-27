---
title: Traps
layout: page
nav_order: 5
---

# Traps

Traps involve the following CSR registers:

* `stvec`: The kernel writes the address of its trap handler code here; RISC-V jumps to the address in stvec to handle the trap.
* `sepc`: When a trap occurs, RISC-V saves the program counter (pc) here (since pc will be overwritten by the value in stvec). The sret (trap return) instruction copies the value from sepc to pc. The kernel can write to sepc to control where the sret instruction writes.
* `scause`: RISC-V places a number here describing the cause of the trap.
* `sscratch`: The kernel trap handler code uses sscratch to help avoid overwriting user registers before saving them.
* `status`: The SIE bit in sstatus controls whether device interrupts are enabled. If the kernel clears SIE, RISC-V delays device interrupts until the kernel sets SIE. The SPP bit indicates whether the trap originated from user mode or management mode and controls which mode sret returns to. We encountered the SIE bit in start.c.

Trap handling is a collaborative effort between hardware and software, making it crucial to distinguish which tasks are performed by hardware versus software. Before invoking the trap handler, the hardware performs the following actions:

1. If the trap is a device interrupt and the SIE bit in `sstatus` is 0, do not proceed with any subsequent actions.
2. Disable the interrupt by clearing the SIE bit in `sstatus`.
3. Copy the program counter (PC) to `sepc`.
4. Save the current mode (User or Supervisor) in the SPP bit of `sstatus`.
5. Set `scause` to a number indicating the trap cause.
6. Set the mode to Supervisor mode.
7. Copy `stvec` to `pc`.
8. Resume execution from the new program counter.

The first and second steps may be confusing. If the SIE bit is 0, indicating device interrupts are disabled, no action is taken. Second, during trap handling, we must prevent another device interrupt from occurring, as it would alter registers like `sepc`, `scause`, and `sstatus`. Hence, we disable device interrupts in step 2.

```
void
trapinithart(void)
{
  w_stvec((uint64)kernelvec);
}
```

`trapinithart()` in `main()` (main.c: 24) initializes `stvec` with the address of `kernelvec` to handle exceptions occurring within the kernel. After `userinit()`, the first process is created, and its `ra` register in the `context` holds a special value: the address of the function `forkret()` (proc.c: 146). `forkret()` executes `prepare_return()`, which sets `stvec` to `TRAMPOLINE + (uservec - trampoline)` (trap.c: 111). Whenever a user-level process encounters an exception, the CPU jumps to this address. What is this address? Note that this is a virtual address. When the process is created, we use `mappages()` to map this address to a physical address called trampoline (proc.c: 190). This address stores an assembly program: trampoline.S.

## trampoline.S

The first function executed is `uservec`:

```assembly
uservec:    
	#
        # trap.c sets stvec to point here, so
        # traps from user space start here,
        # in supervisor mode, but with a
        # user page table.
        #

        # save user a0 in sscratch so
        # a0 can be used to get at TRAPFRAME.
        csrw sscratch, a0

        # each process has a separate p->trapframe memory area,
        # but it's mapped to the same virtual address
        # (TRAPFRAME) in every process's user page table.
        li a0, TRAPFRAME
        
        # save the user registers in TRAPFRAME
        sd ra, 40(a0)
        sd sp, 48(a0)
        sd gp, 56(a0)
        sd tp, 64(a0)
        sd t0, 72(a0)
        sd t1, 80(a0)
        sd t2, 88(a0)
        sd s0, 96(a0)
        sd s1, 104(a0)
        sd a1, 120(a0)
        sd a2, 128(a0)
        sd a3, 136(a0)
        sd a4, 144(a0)
        sd a5, 152(a0)
        sd a6, 160(a0)
        sd a7, 168(a0)
        sd s2, 176(a0)
        sd s3, 184(a0)
        sd s4, 192(a0)
        sd s5, 200(a0)
        sd s6, 208(a0)
        sd s7, 216(a0)
        sd s8, 224(a0)
        sd s9, 232(a0)
        sd s10, 240(a0)
        sd s11, 248(a0)
        sd t3, 256(a0)
        sd t4, 264(a0)
        sd t5, 272(a0)
        sd t6, 280(a0)

	# save the user a0 in p->trapframe->a0
        csrr t0, sscratch
        sd t0, 112(a0)

        # initialize kernel stack pointer, from p->trapframe->kernel_sp
        ld sp, 8(a0)

        # make tp hold the current hartid, from p->trapframe->kernel_hartid
        ld tp, 32(a0)

        # load the address of usertrap(), from p->trapframe->kernel_trap
        ld t0, 16(a0)

        # fetch the kernel page table address, from p->trapframe->kernel_satp.
        ld t1, 0(a0)

        # wait for any previous memory operations to complete, so that
        # they use the user page table.
        sfence.vma zero, zero

        # install the kernel page table.
        csrw satp, t1

        # flush now-stale user entries from the TLB.
        sfence.vma zero, zero

        # call usertrap()
        jalr t0
```

It looks lengthy, but it only does three things:

1. Save the process's current registers to `TRAPFRAME`
2. Set up the kernel runtime environment (stack pointer, page tables, etc.)
3. Call the handler function `usertrap()`

trapframe is a special memory page whose virtual address is the same for every process: the next page after `TRAPFRAME`. As defined in memlayout.h: 59:

```
#define TRAPFRAME (TRAMPOLINE - PGSIZE)
```

The comment in the trapframe definition (proc.h: 31) provides a detailed description of trapframe:

```
// per-process data for the trap handling code in trampoline.S.
// sits in a page by itself just under the trampoline page in the
// user page table. not specially mapped in the kernel page table.
// uservec in trampoline.S saves user registers in the trapframe,
// then initializes registers from the trapframe's
// kernel_sp, kernel_hartid, kernel_satp, and jumps to kernel_trap.
// usertrapret() and userret in trampoline.S set up
// the trapframe's kernel_*, restore user registers from the
// trapframe, switch to the user page table, and enter user space.
// the trapframe includes callee-saved user registers like s0-s11 because the
// return-to-user path via usertrapret() doesn't return through
// the entire kernel call stack.
```

However, some outdated content, such as `usertrapret()`, has been removed in the 2025 edition. These tasks are now handled by `prepare_return()`. It is recommended to review the definition of trapframe (proc.h: 43) at this point, as it provides a clearer understanding of its purpose.

The xv6 book also provides a memory layout diagram for a process:
![umem_layout](./umem_layout.png)
The physical address of the trap frame is allocated via `kalloc()` for each process (proc.c: 129). It differs from the trampoline in memory layout: the trampoline is a program with a single segment of physical memory, where all processes—including the kernel—map their highest virtual memory pages to this physical address. In contrast, the trap frame is a space each process uses to store its own registers. Every process has one, each allocated a single page of physical memory. All can be accessed via `p->trapframe`, though they all map to the same virtual memory address.

After saving registers to the trap frame, the registers required for kernel execution are retrieved from the trap frame. This section is clearly documented: `sp` stores the kernel's stack pointer, `tp` stores the CPU's HART ID, `t0` stores the address of the `usertrap()` function we will jump to, `t1` stores the kernel's page table, and finally `jalr t0` jumps to `usertrap()`.

## trap.c: usertrap() and prepare_return()

```c
uint64
usertrap(void)
{
  int which_dev = 0;

  if((r_sstatus() & SSTATUS_SPP) != 0)
    panic("usertrap: not from user mode");

  // send interrupts and exceptions to kerneltrap(),
  // since we're now in the kernel.
  w_stvec((uint64)kernelvec);  //DOC: kernelvec

  struct proc *p = myproc();

  // save user program counter.
  p->trapframe->epc = r_sepc();

  if(r_scause() == 8){
    // system call

    if(killed(p))
      kexit(-1);

    // sepc points to the ecall instruction,
    // but we want to return to the next instruction.
    p->trapframe->epc += 4;

    // an interrupt will change sepc, scause, and sstatus,
    // so enable only now that we're done with those registers.
    intr_on();

    syscall();
  } else if((which_dev = devintr()) != 0){
    // ok
  } else if((r_scause() == 15 || r_scause() == 13) &&
            vmfault(p->pagetable, r_stval(), (r_scause() == 13)? 1 : 0) != 0) {
    // page fault on lazily-allocated page
  } else {
    printf("usertrap(): unexpected scause 0x%lx pid=%d\n", r_scause(), p->pid);
    printf("            sepc=0x%lx stval=0x%lx\n", r_sepc(), r_stval());
    setkilled(p);
  }

  if(killed(p))
    kexit(-1);

  // give up the CPU if this is a timer interrupt.
  if(which_dev == 2)
    yield();

  prepare_return();

  // the user page table to switch to, for trampoline.S
  uint64 satp = MAKE_SATP(p->pagetable);

  // return to trampoline.S; satp value in a0.
  return satp;
}
```

After performing some checks, the first action is to set the value of `stvec` to the address of `kernelvec`, since we are now in Supervisor mode and the exception should be handed over to the kernel exception handler. Next, the PC is saved in the trap frame of the process where the exception occurred. Then, the value in `scause` is used to determine the cause of the exception.
![scause](./scause.png)
This diagram from the architecture manual shows the `scause` values corresponding to exception causes. 8 corresponds to system calls, 13 to read page faults, and 15 to write page faults—exactly the values we use in our `if` statements.

When the exception is a system call (`scause == 8`), if the process has already been killed, it exits immediately until the parent process calls `wait()` to clean up the process space. This is how we actually kill a process. If you examine `kkill()` (proc.c: 590), you'll see it merely sets the process's `killed` flag to 1 and its `state` to `RUNNABLE`. The actual exit occurs only when the next exception enters `usertrap()`. Getting back to the point: after system call handling completes, we should return to the next instruction following the exception command. This is obvious, so the saved PC value should be incremented by 4. Why not add 4 when saving it? Because some other exceptions, like page faults, require returning to the exception command itself, not the next instruction. At this point, operations on the `sepc`, `scause`, and `sstatus` registers are complete, allowing us to safely enable device interrupts. Finally, once all preparations are finished, `syscall()` is invoked to execute the system call. A detailed analysis of syscall.c follows below.

When the exception is a device interrupt (`devintr() != 0`), the `if` statement is skipped. Subsequent code handles device interrupts. The `devintr()` function determines whether an interrupt originates from an external device, which we will analyze later.

When the exception is a read or write page fault (`scause == 15 || scause == 13`), `vmfault()` is called to allocate a new memory page. This implements the delayed allocation feature added in the 2025 version. At this point, we return to the exception instruction. Since memory has now been allocated, the exception instruction will no longer trigger a page fault.

If none of the above conditions apply, it indicates an unexpected exception, and the process is terminated immediately.

If it is a timer interrupt, corresponding to `which_dev == 2`, this is because in proc.c: 211

```c
  else if(scause == 0x8000000000000005L){
    // timer interrupt.
    clockintr();
    return 2;
    ...
  }
```

This indicates the process has run long enough, so `yield()` is called to schedule the next process. We will analyze this function in proc.c.

Next, `prepare_return()` is called:

```c
prepare_return(void)
{
  struct proc *p = myproc();

  // we're about to switch the destination of traps from
  // kerneltrap() to usertrap(). because a trap from kernel
  // code to usertrap would be a disaster, turn off interrupts.
  intr_off();

  // send syscalls, interrupts, and exceptions to uservec in trampoline.S
  uint64 trampoline_uservec = TRAMPOLINE + (uservec - trampoline);
  w_stvec(trampoline_uservec);

  // set up trapframe values that uservec will need when
  // the process next traps into the kernel.
  p->trapframe->kernel_satp = r_satp();         // kernel page table
  p->trapframe->kernel_sp = p->kstack + PGSIZE; // process's kernel stack
  p->trapframe->kernel_trap = (uint64)usertrap;
  p->trapframe->kernel_hartid = r_tp();         // hartid for cpuid()

  // set up the registers that trampoline.S's sret will use
  // to get to user space.

  // set S Previous Privilege mode to User.
  unsigned long x = r_sstatus();
  x &= ~SSTATUS_SPP; // clear SPP to 0 for user mode
  x |= SSTATUS_SPIE; // enable interrupts in user mode
  w_sstatus(x);

  // set S Exception Program Counter to the saved user pc.
  w_sepc(p->trapframe->epc);
}
```

This is also a new function added in the 2025 version; previously, these were all part of `usertrapret()`. We first disable interrupts. As for the reason, the comment explains it clearly: we are still in Supervisor mode, but to prepare for the return, we need to set `stvec` to the address of `uservec`. If a kernel exception occurs at this point, it would jump to `uservec` for handling, which is unacceptable. Hence, we disable interrupts.

After setting `stvec` to the address of `uservec` within the trampoline program, we then update the relevant values in the trap frame. This may seem unnecessary, but recalling a line in `allocproc()` (proc.c: 146), the newly created process must return from kernel space to user space. Its return address is `forkret()` (proc.c: 503), which calls `prepare_return()`—the very function that initializes these trap-frame values for the new process.

Since `prepare_return()` may be called in Supervisor mode, the SPP value corresponds to Supervisor mode. We must manually modify the SPP value to match User mode, otherwise it will return to kernel space.

Finally, the `epc` stored in the trap frame is written to `sepc` (since we may have manually added 4). When we return via `sret`, the CPU writes `sepc` to `pc`, executing the jump.

Next, returning to the last two lines of `usertrap()`:

```
  // the user page table to switch to, for trampoline.S
  uint64 satp = MAKE_SATP(p->pagetable);

  // return to trampoline.S; satp value in a0.
  return satp;
```

The page table must naturally be updated to the process's page table. How is this updated? We cannot update it within the C program because C cannot manipulate registers unless using inline assembly. As seen in the code, the xv6 approach returns the page table's address. Where does it return to? Since we call it from trampoline.S, it naturally returns to trampoline.S:

```assembly
userret:
        # usertrap() returns here, with user satp in a0.
        # return from kernel to user.

        # switch to the user page table.
        sfence.vma zero, zero
        csrw satp, a0
        sfence.vma zero, zero

        li a0, TRAPFRAME

        # restore all but a0 from TRAPFRAME
        ld ra, 40(a0)
        ld sp, 48(a0)
        ld gp, 56(a0)
        ld tp, 64(a0)
        ld t0, 72(a0)
        ld t1, 80(a0)
        ld t2, 88(a0)
        ld s0, 96(a0)
        ld s1, 104(a0)
        ld a1, 120(a0)
        ld a2, 128(a0)
        ld a3, 136(a0)
        ld a4, 144(a0)
        ld a5, 152(a0)
        ld a6, 160(a0)
        ld a7, 168(a0)
        ld s2, 176(a0)
        ld s3, 184(a0)
        ld s4, 192(a0)
        ld s5, 200(a0)
        ld s6, 208(a0)
        ld s7, 216(a0)
        ld s8, 224(a0)
        ld s9, 232(a0)
        ld s10, 240(a0)
        ld s11, 248(a0)
        ld t3, 256(a0)
        ld t4, 264(a0)
        ld t5, 272(a0)
        ld t6, 280(a0)

	# restore user a0
        ld a0, 112(a0)

        # return to user mode and user pc.
        # usertrapret() set up sstatus and sepc.
        sret

```

There's an issue here. When executing the trampoline in User mode, we use the process's page table, whereas the kernel uses its own page table. We return to the same virtual address, but the physical address may not match. This is why all processes and the kernel's trampoline must map to the same physical memory segment: even with different page tables, we can still resume execution upon returning to the trampoline.

In RISC-V, function return values are stored in `a0`. `csrw satp, a0` writes the page table address returned by `usertrap()` into the `satp` register, completing the page table switch. The subsequent long sequence of `ld` instructions reads back the registers previously saved in the trap frame. Finally, `sret` returns to User mode. One difference between the `useret` function and the previous trampoline function `uservec` is that it does not set up the user-level runtime environment, such as `sp`. This is because `sret` handles that for us.

This completes the entire process of handling a user process exception. Figure 4.1 illustrates the entire flow:
![trap](./trap.png)
Next, we will examine exception handling when it occurs in the kernel.

## kernelvec.S

```assembly
        #
        # interrupts and exceptions while in supervisor
        # mode come here.
        #
        # the current stack is a kernel stack.
        # push registers, call kerneltrap().
        # when kerneltrap() returns, restore registers, return.
        #
.globl kerneltrap
.globl kernelvec
.align 4
kernelvec:
        # make room to save registers.
        addi sp, sp, -256

        # save caller-saved registers.
        sd ra, 0(sp)
        # sd sp, 8(sp)
        sd gp, 16(sp)
        sd tp, 24(sp)
        sd t0, 32(sp)
        sd t1, 40(sp)
        sd t2, 48(sp)
        sd a0, 72(sp)
        sd a1, 80(sp)
        sd a2, 88(sp)
        sd a3, 96(sp)
        sd a4, 104(sp)
        sd a5, 112(sp)
        sd a6, 120(sp)
        sd a7, 128(sp)
        sd t3, 216(sp)
        sd t4, 224(sp)
        sd t5, 232(sp)
        sd t6, 240(sp)

        # call the C trap handler in trap.c
        call kerneltrap
```

This is the first part of exception handling, which stores the register values in memory. It differs from `uservec` in several ways:

* `uservec` uses a trap frame to store register values, while `kernelvec` uses the stack directly.
* `kernelvec` does not require setting up the runtime environment, such as `sp` and `satp`.

Next, `kerneltrap()` is called for processing:

```c
void
kerneltrap()
{
  int which_dev = 0;
  uint64 sepc = r_sepc();
  uint64 sstatus = r_sstatus();
  uint64 scause = r_scause();

  if((sstatus & SSTATUS_SPP) == 0)
    panic("kerneltrap: not from supervisor mode");
  if(intr_get() != 0)
    panic("kerneltrap: interrupts enabled");

  if((which_dev = devintr()) == 0){
    // interrupt or trap from an unknown source
    printf("scause=0x%lx sepc=0x%lx stval=0x%lx\n", scause, r_sepc(), r_stval());
    panic("kerneltrap");
  }

  // give up the CPU if this is a timer interrupt.
  if(which_dev == 2 && myproc() != 0)
    yield();

  // the yield() may have caused some traps to occur,
  // so restore trap registers for use by kernelvec.S's sepc instruction.
  w_sepc(sepc);
  w_sstatus(sstatus);
}
```

It's largely similar to `usertrap()`, except that system calls and page faults won't occur since we're inside the kernel. After processing, it returns to kernelvec:

```assembly
        # restore registers.
        ld ra, 0(sp)
        # ld sp, 8(sp)
        ld gp, 16(sp)
        # not tp (contains hartid), in case we moved CPUs
        ld t0, 32(sp)
        ld t1, 40(sp)
        ld t2, 48(sp)
        ld a0, 72(sp)
        ld a1, 80(sp)
        ld a2, 88(sp)
        ld a3, 96(sp)
        ld a4, 104(sp)
        ld a5, 112(sp)
        ld a6, 120(sp)
        ld a7, 128(sp)
        ld t3, 216(sp)
        ld t4, 224(sp)
        ld t5, 232(sp)
        ld t6, 240(sp)

        addi sp, sp, 256

        # return to whatever we were doing in the kernel.
        sret
```

Restore registers, reset the stack pointer, and return.

## trap.c: clockintr() and devintr()

```c
void
clockintr()
{
  if(cpuid() == 0){
    acquire(&tickslock);
    ticks++;
    wakeup(&ticks);
    release(&tickslock);
  }

  // ask for the next timer interrupt. this also clears
  // the interrupt request. 1000000 is about a tenth
  // of a second.
  w_stimecmp(r_time() + 1000000);
}
```

This function handles timer interrupts. Since different CPUs calculate time differently, we use only CPU0's timing as the standard. When a timer interrupt occurs, we increment `ticks` to inform the kernel of elapsed time. The subsequent `w_stimecmp(r_time() + 1000000)` involves two registers:

* `time`: Contains a hardware-incremented counter at a constant rate; this serves as the concept of current time.
* `stimecmp`: Holds the time at which the CPU will trigger the timer interrupt.

We set `stimecmp` to `time` plus a value, specifying the interval between timer interrupts. Here, 1000000 corresponds to approximately 0.1 seconds. This line means we set the next timer interrupt to occur after 0.1 seconds.

```c
int
devintr()
{
  uint64 scause = r_scause();

  if(scause == 0x8000000000000009L){
    // this is a supervisor external interrupt, via PLIC.

    // irq indicates which device interrupted.
    int irq = plic_claim();

    if(irq == UART0_IRQ){
      uartintr();
    } else if(irq == VIRTIO0_IRQ){
      virtio_disk_intr();
    } else if(irq){
      printf("unexpected interrupt irq=%d\n", irq);
    }

    // the PLIC allows each device to raise at most one
    // interrupt at a time; tell the PLIC the device is
    // now allowed to interrupt again.
    if(irq)
      plic_complete(irq);

    return 1;
  } else if(scause == 0x8000000000000005L){
    // timer interrupt.
    clockintr();
    return 2;
  } else {
    return 0;
  }
}
```

Here we reference the manual's description of `scause`:
![manual_scause](./manual_scause.png)
When an interrupt occurs, `Interrupt` is set to 1. This explains why code checks for exception types using values like `0x8000000000000009L` instead of 9.

When `scause` is `0x8000000000000009L`, it indicates an external interrupt in Supervisor mode (refer back to the interrupt types corresponding to `scause` values mentioned earlier). TODO

When `scause` is `0x8000000000000005L`, it indicates a timer interrupt in Supervisor mode. The timer handler function `clockintr()` is called and returns 2 to mark it as a timer interrupt.

Returning 0 negates this, indicating it is not an external interrupt.

## syscall.c

Like regular functions, system call arguments are stored in registers—potentially integers, addresses, or strings. Our first task is identifying the argument type. When an exception occurs, the trampoline saves registers in the trap frame, so standard arguments can be retrieved from there. However, some parameters are trickier to handle, such as strings. The register only holds the address of the string, while the string's contents reside in the process's virtual memory. This is where `copyinstr()` in vm.c comes in: it copies the string from user space into kernel space.

`fetchstr()` accomplishes this. It extracts the string parameter for a system call, essentially calling `copyin()`.

`argraw()` reads arguments directly from the trap frame but interprets them only as raw `uint64` data.

Subsequent functions `argint()`, `argaddr()`, and `argstr()` further interpret this raw data into their respective types. Notably, `argstr()` calls `fetchstr()` to copy strings from user space into kernel space for use as arguments.

Next comes a series of system call function prototypes.

`syscalls` is an interesting data structure:

`static uint64 (*syscalls[])(void)`

It's an array storing function pointers with `void` as the parameter and `uint64` as the return value. Why no parameters? Because we manually extract arguments using functions starting with `arg`. Constants beginning with `SYS` (defined in syscall.h) serve as indices for function pointers. When invoking a system call, we specify the index `num` and execute the corresponding function via `syscalls[num]()`.

```c
void
syscall(void)
{
  int num;
  struct proc *p = myproc();

  num = p->trapframe->a7;
  if(num > 0 && num < NELEM(syscalls) && syscalls[num]) {
    // Use num to lookup the system call function for num, call it,
    // and store its return value in p->trapframe->a0
    p->trapframe->a0 = syscalls[num]();
  } else {
    printf("%d %s: unknown sys call %d\n",
            p->pid, p->name, num);
    p->trapframe->a0 = -1;
  }
}
```

All system call indices are stored in `a7`, as specified. Knowing the index, we invoke the corresponding function via `syscalls[num]()`, with the result stored in `a0`. Note that we are now in kernel space, while both the index and return value belong to user space. Therefore, we interact with the trap frame, and upon trampoline return, the values from the trap frame are restored to the registers.
