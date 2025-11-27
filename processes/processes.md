---
title: Processes
layout: page
nav_order: 6
---

# Processes

## proc.h

This file defines process-related data structures with highly detailed comments.

The `context` is used to preserve registers during context switches, adhering to the RISC-V calling convention by saving only callee-saved registers. Why does context switching follow the calling convention, while the trap frame in exception handling saves all registers? This is because the `switch()` function for context switching is inherently a function call, naturally adhering to the calling convention. In contrast, exception handling involves an asynchronous jump where we cannot predict which registers will be used. Therefore, the kernel intends to restore all registers to their state at the time of the exception when returning to user space later.

`cpu` stores CPU state, such as the currently executing process and the saved `context`.

`cpus` is an array of `cpu` structures, holding all currently available CPUs.

`trapframe` preserves the process's registers at the time of the trap, as analyzed in the previous section.

`procstate` represents the process state:

* `UNUSED` indicates a process is available. `allocproc()` will only use it to create a new process if it finds an `UNUSED` process.
* `USED` indicates the process is already in use. After finding a process in `allocproc()`, its state is immediately set to `USED`.
* `SLEEPING` indicates the process is sleeping. We will explain the meaning of sleep when analyzing `sleep()`.

* `RUNNABLE` indicates the process environment is configured and ready to run. When the scheduler (`scheduler()`) encounters a `RUNNABLE` process, it will `switch()` to that process to run it and change its state to `RUNNING`.
* `RUNNING` indicates the process is currently running.
* `ZOMBIE` indicates the process has exited but hasn't been cleaned up by the parent process's `wait()`. It remains in a zombie state—dead but still present in the process table.

Next is `proc`, representing a process. This is one of the most important data structures in xv6:

```c
// Per-process state
struct proc {
  struct spinlock lock;

  // p->lock must be held when using these:
  enum procstate state;        // Process state
  void *chan;                  // If non-zero, sleeping on chan
  int killed;                  // If non-zero, have been killed
  int xstate;                  // Exit status to be returned to parent's wait
  int pid;                     // Process ID

  // wait_lock must be held when using this:
  struct proc *parent;         // Parent process

  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Virtual address of kernel stack
  uint64 sz;                   // Size of process memory (bytes)
  pagetable_t pagetable;       // User page table
  struct trapframe *trapframe; // data page for trampoline.S
  struct context context;      // swtch() here to run process
  struct file *ofile[NOFILE];  // Open files
  struct inode *cwd;           // Current directory
  char name[16];               // Process name (debugging)
};
```

* Each process has a spinlock to handle concurrency issues when multiple CPUs operate on the same process.
* `state` represents the process's state.
* `chan` denotes the channel used when the process sleeps. We'll examine this in `sleep()`.
* `killed` indicates whether a process has been killed.
* `xstate` indicates the process exit status, which is also the value returned to the parent process during `wait()`.
* `pid` represents the process ID.

The above elements are shared with the external environment. Therefore, modifying them requires acquiring the lock (`p->lock`).

* `parent` indicates the parent process of this process.

This is also shared state; modifications require holding the `wait_lock`. We'll see why when analyzing `wait()`.

* `kstatck` indicates the address of the kernel stack corresponding to this process.
* `sz` indicates the process's memory size.
* `pagetable` indicates the address of the process's page table.
* `trapframe` indicates the process's trap frame.
* `context` represents the process's context.
* `ofile` is an array of file pointers, indicating open files.
* `cwd` indicates the current working directory.
* `name` indicates the process name.

## proc.c

This file primarily implements process-related operations.

It begins by defining several global variables, whose specific meanings will be explained when we use them later. For now, let's focus on the important `struct proc proc[NPROC]`: all available processes in xv6 are stored in this array. The scheduler sequentially accesses this array to select the next process to run.

`proc_mapstacks()` is the final initialization performed by `kvmmake()`: it allocates a kernel stack for each process. Note that the page table here refers to the kernel page table. The function iterates through all processes, allocates a page of physical memory using `kalloc()`, and calculates the corresponding virtual memory address using the `KSTACK` macro. `KSTACK` is defined in memlayout.h as follows:

```c
#define KSTACK(p) (TRAMPOLINE - ((p)+1)* 2*PGSIZE)
```

The `KSTACK` address is calculated relative to `TRAMPOLINE` (the starting address of the highest-level page). For example, if `p = 0`, the address of `KSTACK(p)` is two pages below `TRAMPOLINE`. The kernel stack addresses for other processes are determined by their positions in the process table.

The final call in the loop invokes `kvmmap()` to map memory with read and write permissions. It is evident that data on the stack cannot be executed, as doing so would introduce security vulnerabilities. At this point, we have obtained the complete kernel virtual memory mapping:
![kmem_layout](../memory/kmem_layout.png)
`procinit()` initializes the process array. `pid_lock` and `wait_lock` are two global locks initialized first. Then, for each process, its status is set to `UNUSED`, followed by setting each process's pointer to the kernel stack.

`cpuid()` returns the CPU's hardware ID (HART ID), stored in the `tp` register. Simply return the value of `tp`.

`mycpu()` simply indexes the `cpus` array using the CPU's HART ID to retrieve the corresponding CPU structure. The `cpus` array represents all CPUs supported by the system.

`myproc()` returns the process currently running on the CPU. `push_off()` and `pop_off()` are defined in spinlock.c (spinlock.c: 89). They disable and re-enable interrupts, respectively, similar to `intr_off()` and `intr_on()`. However, they require matching calls to take effect—for instance, two `pop_off()` operations are needed to undo two `push_off()` operations.

Why disable interrupts? Because returning the current process involves three steps:

1. Read the `tp` register
2. Obtain the CPU: `c = &cpus[id]`
3. Read the current process: `p = c->proc`

If an interrupt occurs between these steps, the CPU might `yield()` to the next process, potentially altering `c->proc` and resulting in an incorrect process.

Why use `push_off()`/`pop_off()` instead of `intr_off()`/`intr_on()`? This is because `push_off`/`pop_off` are nested functions: they can be called multiple times, and interrupts are only re-enabled when the counter returns to zero. This allows calling the `myproc()` function from code that may have already disabled interrupts.

`allocpid()` allocates a PID by simply incrementing the global variable `nextpid` and reassigning its value. Since it manipulates a global variable, a lock must be acquired before execution to prevent concurrent calls to `allocpid()` from other threads.

```c
static struct proc*
allocproc(void)
{
  struct proc *p;

  for(p = proc; p < &proc[NPROC]; p++) {
    acquire(&p->lock);
    if(p->state == UNUSED) {
      goto found;
    } else {
      release(&p->lock);
    }
  }
  return 0;

found:
  p->pid = allocpid();
  p->state = USED;

  // Allocate a trapframe page.
  if((p->trapframe = (struct trapframe *)kalloc()) == 0){
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // An empty user page table.
  p->pagetable = proc_pagetable(p);
  if(p->pagetable == 0){
    freeproc(p);
    release(&p->lock);
    return 0;
  }

  // Set up new context to start executing at forkret,
  // which returns to user space.
  memset(&p->context, 0, sizeof(p->context));
  p->context.ra = (uint64)forkret;
  p->context.sp = p->kstack + PGSIZE;

  return p;
}
```

`allocproc()` is used to allocate memory for a process. The first step is to search: iterate through the process array to find one that remains in the `UNUSED` state. Since process states are shared, a lock must be acquired first to prevent concurrent modifications by other threads. If found, `goto` to `found`; otherwise, release the lock and search for the next one. If none are found, the operation fails and returns 0.

If found (`found`), the PID is allocated and its state is changed to `USED`. Next, `kalloc()` is used to allocate physical memory for the trap frame, and `proc_pagetable(p)` is used to allocate and initialize the page table. Then initialize the process's `context`: the return address `ra` is set to `forkret()`'s address, the stack pointer `sp` is set to `p->kstack + PGSIZE`, and all other fields are set to zero. The rationale for setting `sp` is straightforward, as the stack grows downward. The return address configuration is more complex. Some initializations cannot be completed within the kernel and must be performed within the process context. When the process is first executed by the scheduler, it jumps to `forkret()` to release its lock and perform these initializations. We'll see later what initializations `forkret()` performs. After the `context` is set up, it returns a pointer to the process.

It should be noted that `allocproc()` acquired a child process lock for us using `acquire()`, but did not release it. Any function calling `allocproc()` must manually release this lock.

The natural counterpart to `allocproc()` is `freeproc()`, used to clean up zombie processes that have exited while the parent process is `wait()`ing. It first cleans up the trap frame using `kfree()` and cleans up the page table using `proc_freepagetable()`, thereby freeing all memory allocated by the process. It then sets all parameters to zero and marks the state as `UNUSED`, completing the cleanup process.

`proc_pagetable()` initializes the process's page table. It performs three actions:

1. Calls `uvmcreate()` in vm.c to create the page table
2. Calls `mappages()` in vm.c to map `TRAMPOLINE` to trampoline.S
3. Calls `mappages()` in vm.c to map `TRAPFRAME` to `p->trapframe`

Finally, it returns the initialized page table.

`proc_freepagetable` performs the inverse of `proc_pagetable()` in three steps:

1. Calls `uvmunmap()` in vm.c to unmap `TRAMPOLINE`. `do_free` is set to 0 because trampoline.S is critical code that must not be cleared.
2. Call `uvmunmap()` in vm.c to clear the mapping for `TRAPFRAME`. `do_free` is set to 0 since we already freed its memory in `freeproc()`. Why not release everything here? Because `kexec()` also calls this function when switching page tables, and the process still requires the trap frame.
3. Call `uvmfree()` in vm.c to release the entire page table.

`userinit()` creates the first process `init`, which is the final initialization task for CPU0 in `main()`. `initproc` is a global variable pointing to the `init` process. Note that in `allocproc()`, we did not release the process lock, so we perform this release here as the final step.

`growproc()` increases or decreases the size of a process's memory, used to implement `sbrk()`. The parameter `n` can be either positive or negative: positive increases memory size using `uvmalloc()`, while negative decreases memory size using `uvmdealloc()`.

```c
int
kfork(void)
{
  int i, pid;
  struct proc *np;
  struct proc *p = myproc();

  // Allocate process.
  if((np = allocproc()) == 0){
    return -1;
  }

  // Copy user memory from parent to child.
  if(uvmcopy(p->pagetable, np->pagetable, p->sz) < 0){
    freeproc(np);
    release(&np->lock);
    return -1;
  }
  np->sz = p->sz;

  // copy saved user registers.
  *(np->trapframe) = *(p->trapframe);

  // Cause fork to return 0 in the child.
  np->trapframe->a0 = 0;

  // increment reference counts on open file descriptors.
  for(i = 0; i < NOFILE; i++)
    if(p->ofile[i])
      np->ofile[i] = filedup(p->ofile[i]);
  np->cwd = idup(p->cwd);

  safestrcpy(np->name, p->name, sizeof(p->name));

  pid = np->pid;

  release(&np->lock);

  acquire(&wait_lock);
  np->parent = p;
  release(&wait_lock);

  acquire(&np->lock);
  np->state = RUNNABLE;
  release(&np->lock);

  return pid;
}
```

`kfork()` is a crucial function that creates a new process and copies all memory from the parent process. We will optimize it using copy-on-write technology in the lab.

The first step in creating a new process is naturally `allocproc()`, which handles the initialization of a generic process. Note here: `allocproc()` acquires the child process lock for us but does not release it. We must manually release it after completing all initialization tasks.

Next, we use `uvmcopy()` to fully copy the parent process's virtual memory, ensuring the size `sz` remains equal, and then copy the trap frame. Since we already allocated physical space for the trap frame using `kalloc()` in `allocproc()`, we can directly copy it with `*(np->trapframe) = *(p->trapframe)`.

We are now in kernel space. The values to be returned to user space are stored in the trap frame. For child processes created via `kfork()`, the return value is 0, so we set `np->trapframe->a0` to 0.

Next, we increment the reference count for open file descriptors in the child process. `filedup()` is implemented in file.c, which we'll explain when analyzing that file. Then, we copy the parent process's name using `safestrcpy()` and copy the `pid`.

At this point, we've completed nearly all initialization tasks for the child process except one: marking its state as `RUNNABLE`. Why not mark it now? Because before marking it, we must set `np->parent`, which requires using `wait_lock` (explained when analyzing `wait()`). `wait_lock` must be held before `np->lock`. Since we already hold `np->lock`, the only way is to release it first, set the parent process, and then set the state. This results in releasing and then reacquiring `np->lock`.

The final `return` statement returns to the parent process, naturally returning the child process's PID.

`reparent()` assigns the parent of all a process's child processes to init to handle child process cleanup upon process exit. Without this, all child processes would never be cleaned up by `wait()`, causing memory leaks. Since init never exits, it is responsible for calling `wait()` to clean up these child processes.

I will now explain the following functions in a specific order: `yield()`, `sched()`, `switch()`, `scheduler()`, `forket()`, `sleep()`, `wakeup()`, `kwait()`, `kexit()`, `kkill()`.

`yield()` relinquishes the CPU for one scheduling cycle, ultimately handing control back to `scheduler()` to select the next process to execute. Here lies a point that can be difficult to grasp:

```c
void
yield(void)
{
  struct proc *p = myproc();
  acquire(&p->lock);
  p->state = RUNNABLE;
  sched();
  release(&p->lock);
}
```

In `yield()`, we `acquire()` one lock and then `release()` another lock, but the lock we release is not the same one we acquired here! As we'll see later, the lock acquired here is released in `scheduler()`, while the lock released here was acquired in `scheduler()`. Furthermore, before `yield()`, a process must release all other locks it holds. This is because if we hold other locks, the next process to execute would need to `acquire()` those locks, leading to deadlock: the process is no longer running and cannot release the locks. `yield()` marks the process state as `RUNNABLE` and then hands control over to `sched()`.

```c
void
sched(void)
{
  int intena;
  struct proc *p = myproc();

  if(!holding(&p->lock))
    panic("sched p->lock");
  if(mycpu()->noff != 1)
    panic("sched locks");
  if(p->state == RUNNING)
    panic("sched RUNNING");
  if(intr_get())
    panic("sched interruptible");

  intena = mycpu()->intena;
  swtch(&p->context, &mycpu()->context);
  mycpu()->intena = intena;
}
```

`sched()` performs some checks and saves `intena`. `intena` is a process-related value meaning “interrupt enable,” which tracks whether interrupts are enabled. Since it's a process-related quantity, we must save it first. After saving it, we enter one of the most core functions of scheduling: `switch`.

```assembly
# Context switch
#
#   void swtch(struct context *old, struct context *new);
#
# Save current registers in old. Load from new.


.globl swtch
swtch:
        sd ra, 0(a0)
        sd sp, 8(a0)
        sd s0, 16(a0)
        sd s1, 24(a0)
        sd s2, 32(a0)
        sd s3, 40(a0)
        sd s4, 48(a0)
        sd s5, 56(a0)
        sd s6, 64(a0)
        sd s7, 72(a0)
        sd s8, 80(a0)
        sd s9, 88(a0)
        sd s10, 96(a0)
        sd s11, 104(a0)

        ld ra, 0(a1)
        ld sp, 8(a1)
        ld s0, 16(a1)
        ld s1, 24(a1)
        ld s2, 32(a1)
        ld s3, 40(a1)
        ld s4, 48(a1)
        ld s5, 56(a1)
        ld s6, 64(a1)
        ld s7, 72(a1)
        ld s8, 80(a1)
        ld s9, 88(a1)
        ld s10, 96(a1)
        ld s11, 104(a1)

        ret
```

`swtch()` is used for context switching. Here we call `swtch(&p->context, &mycpu()->context)`, meaning the current context is saved into `p->context`, while the CPU's `mycpu()->context` is read and stored into the current context.

`swtch()` is an assembly function defined in swtch.S. It uses `sd` to save the `ra`, `sp`, and callee saved registers into the `context` represented by the first argument. It then uses `ld` to restore these registers from the `context` represented by the second argument. It differs significantly from ordinary functions: after `ret`, ordinary functions return to their call site, while `swtch()` returns to the `ra` saved in the second `context`. Since `ret` always returns to `ra`, an ordinary function's `ra` is its call address. However, `swtch()` modifies `ra`, thereby altering the return address. What is the `ra` stored in the CPU's `context`?

Recall `main()`: after all initialization completes, every CPU terminates with a function call to `scheduler()`. `scheduler()` also contains a `swtch()`: `swtch(&c->context, &p->context)`. This stores the current context in the CPU's `c->context` and reads the process's `p->context` to store it as the new context. Therefore, the `ra` stored in the CPU is the address of this `swtch()`. After calling `swtch()` within `sched()`, we return to `scheduler()`:

```c
void
scheduler(void)
{
  struct proc *p;
  struct cpu *c = mycpu();

  c->proc = 0;
  for(;;){
    // The most recent process to run may have had interrupts
    // turned off; enable them to avoid a deadlock if all
    // processes are waiting. Then turn them back off
    // to avoid a possible race between an interrupt
    // and wfi.
    intr_on();
    intr_off();

    int found = 0;
    for(p = proc; p < &proc[NPROC]; p++) {
      acquire(&p->lock);
      if(p->state == RUNNABLE) {
        // Switch to chosen process.  It is the process's job
        // to release its lock and then reacquire it
        // before jumping back to us.
        p->state = RUNNING;
        c->proc = p;
        swtch(&c->context, &p->context);

        // Process is done running for now.
        // It should have changed its p->state before coming back.
        c->proc = 0;
        found = 1;
      }
      release(&p->lock);
    }
    if(found == 0) {
      // nothing to run; stop running on this core until an interrupt.
      asm volatile("wfi");
    }
  }
}
```

`scheduler()` is called for each CPU at the end of `main()` and never returns. It performs three actions:

1. Selects a process to run
2. Calls `swtch()` to execute that process
3. After the process completes, control returns to `scheduler()` for processing before the next iteration

Continuing from the previous process, after `schedule()` calls `switch()`, we arrive at the line below the `switch()` statement. `c->proc` is set to 0 because no process is currently running, and `found` is set to 1, indicating there are still processes available to run. The lock is then released. The lock acquired in `yield()` is finally released here. Why release it here? Because process scheduling is a lengthy operation involving numerous shared variables. We must ensure the entire process is atomic; otherwise, other CPUs might encounter unstable states of processes during scheduling.

At this point, the process is in a dormant state. We return to the inner `for` loop to search for the next process.

Each time a process is encountered, the lock is acquired first, as scheduling involves modifying shared variables. If the process is not `RUNNING`, the loop proceeds to the next iteration. If it is, we have found a process to run. Its state is set to `RUNNING`, `cpu->proc` is set to this process, and `switch()` is called to perform a context switch.

Here, the target address switched to by `switch()` depends on two scenarios:

* The process previously called `yield()` to relinquish a scheduling turn or invoked `sleep()` to enter hibernation.
* The process was just forked.

Different scenarios return different addresses. Let's first examine the more familiar first case:

Whether a process previously called `yield()` or `sleep()`, it ultimately invokes `sched()`. Recall the earlier `yield()` example: we also called `swtch()` within `sched()` to return to `scheduler()`. Thus, this `swtch()` call will return us to `sched()`:

```c
  swtch(&p->context, &mycpu()->context);
  mycpu()->intena = intena;
```

Restore the CPU's `intena` value, then return to the calling function.

For `yield()`:

```c
  sched();
  release(&p->lock);
```

Releases the lock acquired in the first statement of the `scheduler()` loop, then returns. The xv6 book describes this process:
![sched](./sched.png)
If it's `sleep()`, we also release this lock (proc.c: 564). We'll analyze `sleep()` in detail later.

Next is the second scenario: a process has just been forked. Recall the final lines of `allocproc()`:

```c
  // Set up new context to start executing at forkret,
  // which returns to user space.
  memset(&p->context, 0, sizeof(p->context));
  p->context.ra = (uint64)forkret;
  p->context.sp = p->kstack + PGSIZE;
```

Here, `ra` in `context` is set to the address of `forkret()`. Therefore, we will `switch` to the `forkret()` function:

```c
void
forkret(void)
{
  extern char userret[];
  static int first = 1;
  struct proc *p = myproc();

  // Still holding p->lock from scheduler.
  release(&p->lock);

  if (first) {
    // File system initialization must be run in the context of a
    // regular process (e.g., because it calls sleep), and thus cannot
    // be run from main().
    fsinit(ROOTDEV);

    first = 0;
    // ensure other cores see first=0.
    __sync_synchronize();

    // We can invoke kexec() now that file system is initialized.
    // Put the return value (argc) of kexec into a0.
    p->trapframe->a0 = kexec("/init", (char *[]){ "/init", 0 });
    if (p->trapframe->a0 == -1) {
      panic("exec");
    }
  }

  // return to user space, mimicing usertrap()'s return.
  prepare_return();
  uint64 satp = MAKE_SATP(p->pagetable);
  uint64 trampoline_userret = TRAMPOLINE + (userret - trampoline);
  ((void (*)(uint64))trampoline_userret)(satp);
}
```

The initialization of `forket()` does not involve shared variables, so no locks are required throughout the process. Note that we still hold the lock acquired in the first statement of the `scheduler()` loop. Since it is no longer needed, we release it first.

We have a static variable `first` used to mark whether a process is the `init` process. Since `init` is the system's first process, it will also be the first to execute the `forkret()` function, setting `first` to 1.

First, `init(ROOTDEV)` initializes the root directory and sets `first` to 0. This synchronization ensures all CPUs see `first` as 0. Consequently, only the `init` process will execute the content within the `if` statement, while all other processes will skip it. Next, `kexec()` executes the `init` program: At this point, we are in kernel mode, and all user-mode registers are saved in the trap frame. Therefore, the program's return value must be stored in `p->trapframe->a0`.

Then, `prepare_return()` is called to prepare for the return to user space. The seemingly redundant code in `prepare_return()` that sets kernel-related registers in the trap frame comes into play here: for the `init` process, this is the first time these values are set in the trap frame.

We set `satp` to the address of the process page table and `trampoline_userret` to the address of the `userret` function in trampoline.S, then execute this peculiar code:

```c
((void (*)(uint64))trampoline_userret)(satp)
```

Let's break it down. `(void (*)(uint64))` casts the address `trampoline_userret` into a function pointer that takes a `uint64` argument and returns `void`. The function pointer is followed by `(satp)`, meaning this function is called with `satp` as its argument. According to the calling convention, the value of `satp` is stored in `a0`. Now, let's revisit what `userret` does:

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

It writes the value of `a0` into `satp`, which is precisely the address of the process page table we just obtained. Next, it restores the registers from the trap frame. What's in the trap frame? Remember `kfork()`? We copied the parent process's trap frame entirely, so at this point, the trap frame already contains the values for the corresponding registers to return to user space. After restoring these values, it performs a `sret` to user space, completing the scheduling of the newly forked process.

`sleep()` manually puts the process to sleep. It takes two arguments: `chan` and `lk`. `chan` is the channel on which the process sleeps, while `lk` is the conditional lock used to prevent lost wake-up. The process must hold this lock before calling `sleep()` and pass it as an argument. Here's an example of `sleep()` usage in an xv6 pipeline:

```c
piperead(pipe){
acquire(&pipe->lock);
while(there is no data in pipe->buffer){
// ZZZ
sleep(&pipe, &pipe->lock);
}
remove the data from the pipe;
release(&pipe->lock);
}
```

As we discussed, it first acquires the conditional lock `pipe->lock`, uses a `while()` loop to check if the pipe buffer is empty, and then calls `sleep()` to suspend the process, allowing the scheduler to move on to the next process.

```c
void
sleep(void *chan, struct spinlock *lk)
{
  struct proc *p = myproc();

  // Must acquire p->lock in order to
  // change p->state and then call sched.
  // Once we hold p->lock, we can be
  // guaranteed that we won't miss any wakeup
  // (wakeup locks p->lock),
  // so it's okay to release lk.

  acquire(&p->lock);  //DOC: sleeplock1
  release(lk);

  // Go to sleep.
  p->chan = chan;
  p->state = SLEEPING;

  sched();

  // Tidy up.
  p->chan = 0;

  // Reacquire original lock.
  release(&p->lock);
  acquire(lk);
}
```

We acquire the process lock before releasing the condition lock, which will be released in `scheduler()` after we call `sched()`. Acquiring this lock must precede the condition lock release to ensure that this process holds at least one lock between the `while` condition check and `scheduler()` scheduling the next process. As we will see later, waking up a process requires holding both locks simultaneously. This operation cannot occur after the `while` loop but before the `sleep` call, thereby preventing lost wake-ups:
![sw](./sw.png)
Since we changed the process state to `SLEEPING`, `scheduler()` will not run this process on its next iteration until another process calls `wakeup()` on the same channel. Below is an example of `wakeup()` usage in an xv6 pipeline:

```c
pipewrite(pipe){
acquire(&pipe->lock);
append data to pipe->buffer;
wakeup(&pipe);
release(&pipe->lock);
}
```

After writing data to the buffer, the condition in the `while` loop of `piperead()` becomes false, causing the `sleep()` call to exit the loop upon return. If multiple processes are sleeping on the same channel simultaneously, `wakeup()` will wake them all. The first process to acquire the condition lock (the last line of `sleep()`) will clear the buffer, complete the execution of `piperead()`, and then release the condition lock. Other processes acquiring the condition lock will find the `while` condition true again and resume sleeping.

```c
void
wakeup(void *chan)
{
  struct proc *p;

  for(p = proc; p < &proc[NPROC]; p++) {
    if(p != myproc()){
      acquire(&p->lock);
      if(p->state == SLEEPING && p->chan == chan) {
        p->state = RUNNABLE;
      }
      release(&p->lock);
    }
  }
}
```

The logic of `wakeup()` is straightforward: it iterates through the entire process table, locates processes sleeping on the same channel, and changes their state to `RUNNABLE`.

After `wakeup()` wakes a process, the next time `scheduler()` encounters this process, it will run it and return to the line following `sched()` inside `sleep()`. We clear `p->chan`, release the lock `p->lock` acquired in `scheduler()`, and reacquire the condition lock.

`kwait()` waits for a child process to exit and returns its PID:

```c
int
kwait(uint64 addr)
{
  struct proc *pp;
  int havekids, pid;
  struct proc *p = myproc();

  acquire(&wait_lock);

  for(;;){
    // Scan through table looking for exited children.
    havekids = 0;
    for(pp = proc; pp < &proc[NPROC]; pp++){
      if(pp->parent == p){
        // make sure the child isn't still in exit() or swtch().
        acquire(&pp->lock);

        havekids = 1;
        if(pp->state == ZOMBIE){
          // Found one.
          pid = pp->pid;
          if(addr != 0 && copyout(p->pagetable, addr, (char *)&pp->xstate,
                                  sizeof(pp->xstate)) < 0) {
            release(&pp->lock);
            release(&wait_lock);
            return -1;
          }
          freeproc(pp);
          release(&pp->lock);
          release(&wait_lock);
          return pid;
        }
        release(&pp->lock);
      }
    }

    // No point waiting if we don't have any children.
    if(!havekids || killed(p)){
      release(&wait_lock);
      return -1;
    }

    // Wait for a child to exit.
    sleep(p, &wait_lock);  //DOC: wait-sleep
  }
}
```

`kwait()` first acquires the `wait_lock`, a condition lock that prevents the parent process from missing the child's `wakeup()` call. It then enters an infinite loop. Within this loop, it iterates through the process table to locate child processes in the `ZOMBIE` state. If found, it copies the process exit status `pp->xstate` to `addr`, cleans up the process using `freeproc()`, and returns the process PID. If none is found, it first checks whether any child processes exist. If there are none at all, `kwait()` is unnecessary and the function exits directly. If child processes exist, it must wait for them to exit by calling `sleep()` to enter a sleep state. At this point, it still holds the `wait_lock`.

```c
void
kexit(int status)
{
  struct proc *p = myproc();

  if(p == initproc)
    panic("init exiting");

  // Close all open files.
  for(int fd = 0; fd < NOFILE; fd++){
    if(p->ofile[fd]){
      struct file *f = p->ofile[fd];
      fileclose(f);
      p->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(p->cwd);
  end_op();
  p->cwd = 0;

  acquire(&wait_lock);

  // Give any children to init.
  reparent(p);

  // Parent might be sleeping in wait().
  wakeup(p->parent);

  acquire(&p->lock);

  p->xstate = status;
  p->state = ZOMBIE;

  release(&wait_lock);

  // Jump into the scheduler, never to return.
  sched();
  panic("zombie exit");
}
```

The `kexit()` function is used to exit a process. The `init` process never exits, so attempting to exit it will cause the system to panic. Exiting processes remain in a zombie state until their parent process calls `wait()`. We first close all open files, then acquire the `wait_lock`. **When we successfully acquire the `wait_lock`, it is either before `kwait()` was called or after the parent process has fully entered sleep.** Since this process is about to exit, we use `reparent()` to transfer all its children to the `init` process. We then wake up the parent process. **At this point, the parent process is awakened but remains blocked in `sleep()` because we hold the `wait_lock`.** The parent process will only exit `sleep()` after we set the child's exit status. Furthermore, we hold the child's lock, preventing `kwait()` from proceeding to its next iteration until `scheduler()` releases the child's lock. After setting the exit status and `ZOMBIE` state, release the `wait_lock`, schedule the next process, and await the parent process's `kwait()` to clean up.

```c
int
kkill(int pid)
{
  struct proc *p;

  for(p = proc; p < &proc[NPROC]; p++){
    acquire(&p->lock);
    if(p->pid == pid){
      p->killed = 1;
      if(p->state == SLEEPING){
        // Wake process from sleep().
        p->state = RUNNABLE;
      }
      release(&p->lock);
      return 0;
    }
    release(&p->lock);
  }
  return -1;
}
```

Unlike `kexit()`, `kkill()` allows one process to request another process to exit. We cannot directly kill the process because it may be performing critical tasks. Therefore, we choose to set `p->killed`, causing the process to exit on its own the next time it enters the trap. First, we locate the process with the specified PID, set `killed` to 1, and set its state to `RUNNABLE`. The next time this process attempts to return to user space, it will exit within `usertrap()` (trap.c: 80).

However, the implementation of `kkill()` is not flawless. The xv6 book offers some explanations:
![kill](kill.png)
`setkilled()` directly sets `p->killed`—a straightforward approach used only in `usertrap()` to handle unexpected exceptions.

`killed()` checks whether a process has been killed, widely used in `sleep` loops to monitor `killed` status. The “Sleep and Wakeup” section of the xv6 book provides detailed explanations.

The functions `either_copyout()` and `either_copyin()` differ from `copyin()` and `copyout()` in one key aspect: their targets can reside either in user space or kernel space. This distinction is crucial for implementing console and filesystem operations.

## pipe.c

The pipe is an example of synchronizing two processes using `sleep()` and `wakeup()`, which we have seen before. Now let's analyze the specific implementation of the pipe.

```c
struct pipe {
  struct spinlock lock;
  char data[PIPESIZE];
  uint nread;     // number of bytes read
  uint nwrite;    // number of bytes written
  int readopen;   // read fd is still open
  int writeopen;  // write fd is still open
};
```

The pipe comes with a buffer `data[]`, which is a circular array. Bytes written beyond `data[PIPESIZE - 1]` are actually written into `data[0]`. However, the read and write counters do not behave this way. This is why we later use `data[nread % PIPESIZE]` instead of `data[nread]`. `nread` represents the number of bytes read, `nwrite` represents the number of bytes written, `readopen` indicates whether the file descriptor for reading is open, and `writeopen` indicates whether the file descriptor for writing is open.

```c
pipealloc(struct file **f0, struct file **f1)
{
  struct pipe *pi;

  pi = 0;
  *f0 = *f1 = 0;
  if((*f0 = filealloc()) == 0 || (*f1 = filealloc()) == 0)
    goto bad;
  if((pi = (struct pipe*)kalloc()) == 0)
    goto bad;
  pi->readopen = 1;
  pi->writeopen = 1;
  pi->nwrite = 0;
  pi->nread = 0;
  initlock(&pi->lock, "pipe");
  (*f0)->type = FD_PIPE;
  (*f0)->readable = 1;
  (*f0)->writable = 0;
  (*f0)->pipe = pi;
  (*f1)->type = FD_PIPE;
  (*f1)->readable = 0;
  (*f1)->writable = 1;
  (*f1)->pipe = pi;
  return 0;

 bad:
  if(pi)
    kfree((char*)pi);
  if(*f0)
    fileclose(*f0);
  if(*f1)
    fileclose(*f1);
  return -1;
}
```

`pipealloc()` initializes a pipe. It first calls `filealloc()` on `f0` and `f1` to create file structures, then allocates a pipe structure `pi` using `kalloc()`. Both files associated with `pid` are opened with initial byte counts of 0 for both writes and reads. The file types are then set to pipe, with one designated as read-only and the other as write-only.

```c
int
pipewrite(struct pipe *pi, uint64 addr, int n)
{
  int i = 0;
  struct proc *pr = myproc();

  acquire(&pi->lock);
  while(i < n){
    if(pi->readopen == 0 || killed(pr)){
      release(&pi->lock);
      return -1;
    }
    if(pi->nwrite == pi->nread + PIPESIZE){ //DOC: pipewrite-full
      wakeup(&pi->nread);
      sleep(&pi->nwrite, &pi->lock);
    } else {
      char ch;
      if(copyin(pr->pagetable, &ch, addr + i, 1) == -1)
        break;
      pi->data[pi->nwrite++ % PIPESIZE] = ch;
      i++;
    }
  }
  wakeup(&pi->nread);
  release(&pi->lock);

  return i;
}

```

`pipewrite()` is similar to the previously analyzed `wakeup()`. It first acquires `pi->lock`, which is a condition lock. The `while` loop checks whether `n` bytes have been written; if not, it continues looping. Within the loop, it first verifies that the file being read by `pi` is open and that the process has not been killed (the xv6 book discusses why checking for killing is necessary). Next, it checks if the buffer is full: `pi->nwrite == pi->nread + PIPESIZE`. If the buffer is full, it uses `wakeup()` to wake up the `piperead()` process sleeping on the `pi->nread` channel, then uses `sleep()` to make this process sleep on the `pi->nwrite` channel. If the buffer is not yet full, we need to continue writing data into it. We use `copyin()` to write one byte at a time until the buffer is full or `n` bytes have been written.

After writing `n` bytes, exit the loop, wake up the `piperead()` process sleeping on the `pi->nread` channel, release the condition lock, and return the number of bytes written, `i`.

```c
int
piperead(struct pipe *pi, uint64 addr, int n)
{
  int i;
  struct proc *pr = myproc();
  char ch;

  acquire(&pi->lock);
  while(pi->nread == pi->nwrite && pi->writeopen){  //DOC: pipe-empty
    if(killed(pr)){
      release(&pi->lock);
      return -1;
    }
    sleep(&pi->nread, &pi->lock); //DOC: piperead-sleep
  }
  for(i = 0; i < n; i++){  //DOC: piperead-copy
    if(pi->nread == pi->nwrite)
      break;
    ch = pi->data[pi->nread++ % PIPESIZE];
    if(copyout(pr->pagetable, addr + i, &ch, 1) == -1)
      break;
  }
  wakeup(&pi->nwrite);  //DOC: piperead-wakeup
  release(&pi->lock);
  return i;
}
```

The overall structure of `piperead()` is similar to `pipewrite()`. It first acquires the condition lock. When the buffer is empty (`pi->nread == pi->nwrite`) and the write file descriptor is open, it enters the loop. Within the loop, just like in `pipewrite()`, it first checks if the process has been killed, then calls `sleep()`. When awakened and the buffer is non-empty, it indicates data is available for reading. Within the `for` loop, `copyout()` reads one byte at a time from the address `addr + i`. Upon completion, it wakes the `pipewrite()` process sleeping on `pi->nwrite`, releases the condition lock, and returns the number of bytes read, `i`.

## exec.c

We know that the shell executes a program by first forking a child process, then using `exec` to run it within that child process. We previously examined `kfork()` in `proc.c`; now we'll explore the implementation of `kexec()`.

Binary files in xv6 use the ELF (Executable and Linkable Format) format, defined in `elf.h`. Many of `kexec()`'s memory mapping operations adhere to the ELF format standard.

Before analyzing `kexec()`, let's examine some supporting functions.

`flags2perm()` maps ELF permissions to PTE permission bits. For instance, in the first `if` statement, we know from `#define ELF_PROG_FLAG_EXEC 1` (elf.h: 40) that the execute bit is the first bit—hence the check `flags & 0x1`. Similarly, `#define ELF_PROG_FLAG_WRITE 2` (elf.h: 41) indicates the write permission bit is the second bit, hence the check `flags & 0x2`.

`loadseg()` loads the ELF program segment into the page table at virtual address `va`. Since memory is loaded page by page, the `for` loop's step size is `PGSIZE`. Within the loop, `walkaddr()` first locates the physical address corresponding to `va`. If `sz - i < PGSIZE`, it indicates we have reached the last segment. Loading another page would cause an out-of-bounds error, so the load size should be `sz - i`. With the address and size known, `readi()` is used to load this segment of the program from inode `ip` to physical address `pa`.

Next is `kexec()`:

```c
  begin_op();

  // Open the executable file.
  if((ip = namei(path)) == 0){
    end_op();
    return -1;
  }
  ilock(ip);
```

`begin_op()` is the function to be called before each file system system call. It opens the file and locks the inode if successful.

```c
  // Read the ELF header.
  if(readi(ip, 0, (uint64)&elf, 0, sizeof(elf)) != sizeof(elf))
    goto bad;

  // Is this really an ELF file?
  if(elf.magic != ELF_MAGIC)
    goto bad;

  if((pagetable = proc_pagetable(p)) == 0)
    goto bad;
```

First, read the ELF header; if reading fails, execution fails. If the ELF's `magic` field equals `ELF_MAGIC` as defined in elf.h, it is an ELF file; otherwise, execution fails. Next, create a page table for process `p`; if creation fails, execution fails.

```c
  // Load program into memory.
  for(i=0, off=elf.phoff; i<elf.phnum; i++, off+=sizeof(ph)){
    if(readi(ip, 0, (uint64)&ph, off, sizeof(ph)) != sizeof(ph))
      goto bad;
    if(ph.type != ELF_PROG_LOAD)
      continue;
    if(ph.memsz < ph.filesz)
      goto bad;
    if(ph.vaddr + ph.memsz < ph.vaddr)
      goto bad;
    if(ph.vaddr % PGSIZE != 0)
      goto bad;
    uint64 sz1;
    if((sz1 = uvmalloc(pagetable, sz, ph.vaddr + ph.memsz, flags2perm(ph.flags))) == 0)
      goto bad;
    sz = sz1;
    if(loadseg(pagetable, ph.vaddr, ip, ph.off, ph.filesz) < 0)
      goto bad;
  }
```

Use a `for` loop to load the program into memory. `elf.phoff` is the program header table file offset, while `elf.phnum` is the number of entries in the program header table. The loop initialization has two elements: `i=0` and `off=elf.phoff`. The update condition also has two parts: `i++` and `off+=sizeof(ph)`. Each time the entry count increments by 1, the offset is adjusted by the size of the program header.

For each program header, it is first read from the inode into `ph`, undergoes a series of checks, and then an entry is created in the page table using `uvmalloc()`. The entry's `oldsz` is set to `sz`, `newsz` to `ph.vaddr + ph.memsz`, and the permissions to `flags2perm(ph.flags)`. Then, `loadseg()` loads the program header starting at `ph.vaddr` with an offset of `ph.off` and a size of `ph.filesz`. After the loop completes, the entire program is loaded into memory.

```c
  iunlockput(ip);
  end_op();
  ip = 0;
```

The loading process is complete. Unlock the inode, terminate the filesystem system call, and set the inode to 0. The next task is to configure the process to run the program.

```c
  p = myproc();
  uint64 oldsz = p->sz;

  // Allocate some pages at the next page boundary.
  // Make the first inaccessible as a stack guard.
  // Use the rest as the user stack.
  sz = PGROUNDUP(sz);
  uint64 sz1;
  if((sz1 = uvmalloc(pagetable, sz, sz + (USERSTACK+1)*PGSIZE, PTE_W)) == 0)
    goto bad;
  sz = sz1;
  uvmclear(pagetable, sz-(USERSTACK+1)*PGSIZE);
  sp = sz;
  stackbase = sp - USERSTACK*PGSIZE;
```

This section allocates the user stack. By rounding `sz` up to the nearest page boundary, `uvmalloc()` allocates a virtual memory block of size `(USERSTACK + 1) * PGSIZE`. Here, `USERSTACK` is defined in param.h as 1, representing the size of the user stack in pages. This line means: allocate a memory block of size `USERSTACK + 1`. Why add one? This extra page serves as a guard page to prevent stack overflows. In the next line, `uvmclear` invalidates the lowest page. If a stack overflow occurs, it would access invalid memory, triggering a segmentation fault.

```c
  // Copy argument strings into new stack, remember their
  // addresses in ustack[].
  for(argc = 0; argv[argc]; argc++) {
    if(argc >= MAXARG)
      goto bad;
    sp -= strlen(argv[argc]) + 1;
    sp -= sp % 16; // riscv sp must be 16-byte aligned
    if(sp < stackbase)
      goto bad;
    if(copyout(pagetable, sp, argv[argc], strlen(argv[argc]) + 1) < 0)
      goto bad;
    ustack[argc] = sp;
  }
  ustack[argc] = 0;
```

This section initializes the user stack by copying the `argv` arguments onto it. `sp -= strlen(argv[argc]) + 1` reserves space for the arguments, with the extra 1 accounting for the terminating `‘\0’` character. `sp -= sp % 16` aligns the stack pointer. Next, `copyout()` copies the kernel's `argv` parameters to `sp` in user space. Additionally, an array `ustack[]` is maintained to store the address of each argument.

```c
  // push a copy of ustack[], the array of argv[] pointers.
  sp -= (argc+1) * sizeof(uint64);
  sp -= sp % 16;
  if(sp < stackbase)
    goto bad;
  if(copyout(pagetable, sp, (char *)ustack, (argc+1)*sizeof(uint64)) < 0)
    goto bad;
```

In this section, we push a copy of `ustack[]` onto the user stack to set the return value for `argv`.

```c
  // a0 and a1 contain arguments to user main(argc, argv)
  // argc is returned via the system call return
  // value, which goes in a0.
  p->trapframe->a1 = sp;
```

The values of `argc` and `argv` are passed to `main` through the system call return path: `argc` is passed via the system call return value into `a0`, while `argv` is passed through the process trap frame's `a1`.

```c
  // Save program name for debugging.
  for(last=s=path; *s; s++)
    if(*s == '/')
      last = s+1;
  safestrcpy(p->name, last, sizeof(p->name));
```

As noted in the comment, the program name is saved for debugging purposes.

```c
  // Commit to the user image.
  oldpagetable = p->pagetable;
  p->pagetable = pagetable;
  p->sz = sz;
  p->trapframe->epc = elf.entry;  // initial program counter = main
  p->trapframe->sp = sp; // initial stack pointer
  proc_freepagetable(oldpagetable, oldsz);
```

Apply initialization to process `p`. `p` has its own page table (from the fork), and we create a new page table to replace it, so the old page table must be destroyed using `proc_freepagetable()`. `elf.entry` is the program's starting address, which is assigned to `p->trapframe->epc`. After returning to user space, the program will resume execution from this location.

```c
  return argc; // this ends up in a0, the first argument to main(argc, argv)
```

Return `argc`.

```c
 bad:
  if(pagetable)
    proc_freepagetable(pagetable, sz);
  if(ip){
    iunlockput(ip);
    end_op();
  }
  return -1;
```

When `exec` fails, it jumps here to destroy the newly created page table and return -1. We previously saw the old page table destruction at the final step. This prevents a scenario where an error during new page table initialization leaves the process without a usable page table.
