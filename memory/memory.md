---
title: Memory
layout: page
nav_order: 4
---

# Memory

Memory management involves two files: kalloc.c and vm.c. kalloc.c implements the dynamic memory allocation functions `kalloc()` and `kfree()` for physical memory, analogous to the C standard library's `malloc()` and `free()`. vm.c implements virtual memory operations, though some functions simulate CPU behavior rather than hardware-level implementations.

## kalloc.c

First, several key definitions:

`end` appears as a char array but actually represents the first address following kernel code, defined in kernel.ld. kernel.ld is a linker script defining the kernel's memory layout to ensure proper startup and memory management.

`struct run` is a linked list used to implement the explicit free list.

`kmem` is the head of the free list, managing the free list itself. Since the free list must read and write shared memory, it must be locked.

`kinit()` is the third initialization performed by `main()`: memory initialization. It calls `freerange()` to `free()` all memory from `end` (the first address after kernel code) to `PHYSTOP` (the endpoint of physical memory). After `kinit()`, all available memory is initialized and managed by the free list (see `kfree` implementation below).

`freerange()` is a helper function that performs `kfree()` on a large contiguous memory block larger than a page.

```c
void
kfree(void *pa)
{
  struct run *r;

  if(((uint64)pa % PGSIZE) != 0 || (char*)pa < end || (uint64)pa >= PHYSTOP)
    panic("kfree");

  // Fill with junk to catch dangling refs.
  memset(pa, 1, PGSIZE);

  r = (struct run*)pa;

  acquire(&kmem.lock);
  r->next = kmem.freelist;
  kmem.freelist = r;
  release(&kmem.lock);
}
```

`kfree()` is a critically important function in xv6, warranting careful examination. It first performs some sanity checks, then uses `memset()` to initialize the entire page starting at `pa` to 1.

Here lies a critical question: Where do we store the free list? The answer is within the very page being freed by `free()`. We've just initialized this entire page to 1, and now we must make another change: create a node for the free list in-place.

We use `r` to treat `pa` as a pointer to a `struct run`. `r->next` is set to the current head of the free list, `kmem.freelist`, and then `kmem.freelist` is set to `r`. This adds `r` to the free list. Note that we effectively have a new free list node `struct run`, but we don't explicitly create it; instead, we operate directly on `pa` as a pointer to `struct run`. Thus, the page freed by `free()` does not contain all ones; it also holds the address of the next node in the free list. Specifically, a page is 4096 bytes: the first 8 bytes store the address of the next free list node, while the remaining 4088 bytes are all ones.

Additionally, since we are modifying shared memory, the two lines operating on the free list are within a critical section and require locking.

```c
kalloc(void)
{
  struct run *r;

  acquire(&kmem.lock);
  r = kmem.freelist;
  if(r)
    kmem.freelist = r->next;
  release(&kmem.lock);

  if(r)
    memset((char*)r, 5, PGSIZE); // fill with junk
  return (void*)r;
}

```

`kalloc()` is equally important as `kfree()`. Understanding `kfree()` and the structure of the free list makes grasping `kalloc()` straightforward.

First, the two lines operating on the free list are critical sections requiring locking. Let `r` be the address of the free list head. Typically, `r` is not zero. We set the head to the next node, remove node `r` from the free list, initialize the entire page with `memset`, and return the starting address `r`. A special case occurs when all free lists are exhausted, where `r` holds the value 0.

To understand why, we must start with `kinit()`. Before executing `kinit()`, since `kmem` is a global variable, `kmem.freelist`—the tail pointer of the free list—is initialized to 0. Then `kinit()` is executed, growing the free list starting from the initial `kmem.freelist`. When the free list is exhausted and no memory remains to allocate, we loop back to the tail. Since the tail value is 0, `r` also becomes 0. Thus, `r` equaling 0 indicates all memory has been allocated.

When `r` equals 0, accessing `r->next` would cause an error. Therefore, the code adds an `if(r)` check before `r->next`. The same logic applies to the subsequent `memset`.

`kalloc()` returns the starting address of the newly allocated page. If no memory is allocated, it returns 0.

 Note that both `kalloc()` and `kfree()` directly manipulate physical memory. When analyzing vm.c below, it is crucial to mentally distinguish between virtual memory and physical memory.

## vm.c

In vm.c, functions starting with `k` are kernel-level functions, while those starting with `u` are user-level functions. Functions suffixed with `vm` relate to virtual memory. For example, `kvmmake()` is a kernel-level virtual memory function, and `uvmcreate()` is a user-level virtual memory function.

Page tables reside in memory and are managed by hardware. Their core data type is `pagetable_t`, defined in riscv.h: 348 as a pointer to `uint64`, which actually points to the RISC-V root page table page.

`etext` is defined in kernel.ld: 20, marking the end of kernel code.

`trampoline` is the address of the trap handler, implemented in assembly instructions within trampoline.S. We will analyze the implementation of trampoline.S in the Trap section.

`kvmmake()` is an auxiliary function for `kvminit()`, which is the fourth initialization performed by `main()`, following `kinit()`. `kvmmake()` first allocates a page using `kalloc()` to store the kernel's page table, initializing all entries to zero. It then maps the kernel's page table according to Figure 3.3. This mapping is performed by `kvmmap()`, which is essentially an error-checked version of `mappages()`. We will revisit the mapping principles later. Certain special constants, such as `UART0` and `PLIC`, are defined in `memlayout.h` and correspond to addresses in the diagram. For example, the line mapping the memory code:

```c
  kvmmap(kpgtbl, KERNBASE, KERNBASE, (uint64)etext-KERNBASE, PTE_R | PTE_X);
```

The virtual address starts at `KERNBASE`, i.e., `0x80000000L` (memlayout.h: 39), and the physical address also starts at `KERNBASE`. This is because, except for the trampoline and kernel stack, all kernel virtual memory is directly mapped. The mapped size is `(uint64)etext-KERNBASE`, which corresponds to the size of the Kernel text section shown in the diagram. This region has permissions `PTE_R | PTE_X`, meaning it is read-only and executable only, as we do not want user-space programs to modify kernel code. Another example is the line mapping the trampoline:

```c
  kvmmap(kpgtbl, TRAMPOLINE, (uint64)trampoline, PGSIZE, PTE_R | PTE_X);
```

The virtual address starting point is `TRAMPOLINE`, i.e., `MAXVA - PGSIZE` (memlayout.h: 44), which coincides with the highest-positioned virtual address page. The physical address start point is `(uint64)trampoline`, which is the address where the trampoline code is stored. This ensures that whenever an exception occurs, the PC jumps to the highest-address virtual page to execute the trampoline code.

Next, `kvmmake()` calls `proc_mapstacks()` to allocate a kernel stack for each process. We'll examine its implementation in detail in the Process section. Finally, it returns the address of the page table.
![kmem_layout](./kmem_layout.png)
`kvminit()` sets the global variable `kernel_pagetable` to the kernel page table we just created.

`kvminithart()` is the fifth initialization performed by `main()`. It writes the address of the newly created `kernel_pagetable` into the `satp` register. The CPU will now use this page table for paging operations.

`walk()` and `mappages()` are the two most critical functions in the entire virtual memory system. While they are implemented by hardware (MMU) in practice, their operations are simulated here to demonstrate how page tables translate and establish mappings.

```c
pte_t *
walk(pagetable_t pagetable, uint64 va, int alloc)
{
  if(va >= MAXVA)
    panic("walk");

  for(int level = 2; level > 0; level--) {
    pte_t *pte = &pagetable[PX(level, va)];
    if(*pte & PTE_V) {
      pagetable = (pagetable_t)PTE2PA(*pte);
    } else {
      if(!alloc || (pagetable = (pde_t*)kalloc()) == 0)
        return 0;
      memset(pagetable, 0, PGSIZE);
      *pte = PA2PTE(pagetable) | PTE_V;
    }
  }
  return &pagetable[PX(0, va)];
}
```
`walk()` provides the result of translating a virtual address in the page table. `pte_t` abstracts page table entries and is defined as `uint64` in riscv.h: 347. Recalling the structure of Sv39 virtual addresses, translation occurs in three stages. The first level starts from L2, corresponding to `level` being 2 in the first loop of the code. Analyzing the first line of the loop, `PX(2, va)`, as mentioned in the riscv.h section, is used to read the value from L2. We use L2 as an index in the `pagetable` to obtain the translated PTE. Using the `&` operator to take its address yields `pte` (which is a pointer to the PTE). If this PTE is valid, converting it to a physical address yields the address of the next-level page table. This address is assigned to `pagetable` to initiate the next-level loop. If the PTE is invalid, it indicates no further page table exists, meaning the sought physical address is nonexistent. The `alloc` parameter determines whether to create a new page table. If creation is not desired, translation fails and 0 is returned. Otherwise, `kalloc()` attempts to allocate a new page table. If `kalloc()` fails, translation fails and 0 is returned. If `kalloc()` succeeds, `memset()` initializes the page table to zero and updates the PTE to make it a valid page table entry. Note this loop iterates only twice. The final translation occurs within the `return` statement, representing L0 translation with `level` set to 0. Ultimately, we obtain the PTE mapping the virtual address to its physical address.

`walkaddr()` performs the broader translation by directly returning the physical address. It essentially converts the PTE obtained from `walk()` into a physical address using `PTE2PA`.

```c
int
mappages(pagetable_t pagetable, uint64 va, uint64 size, uint64 pa, int perm)
{
  uint64 a, last;
  pte_t *pte;

  if((va % PGSIZE) != 0)
    panic("mappages: va not aligned");

  if((size % PGSIZE) != 0)
    panic("mappages: size not aligned");

  if(size == 0)
    panic("mappages: size");

  a = va;
  last = va + size - PGSIZE;
  for(;;){
    if((pte = walk(pagetable, a, 1)) == 0)
      return -1;
    if(*pte & PTE_V)
      panic("mappages: remap");
    *pte = PA2PTE(pa) | perm | PTE_V;
    if(a == last)
      break;
    a += PGSIZE;
    pa += PGSIZE;
  }
  return 0;
}
```

`mappages()` establishes new mappings in the page table, which is the core functionality of `kvmmap()`. Pages are the smallest unit of virtual memory operations. Each page table entry represents an entire page of memory, so mappings are naturally established on a per-page basis. First, we use `walk()` to translate the virtual address, obtaining a `pte` containing the physical address. `PA2PTE` converts `pa` into a PTE. We OR it with `PTE_V` to make it valid, OR it with `perm` to add any additional permissions we desire, and assign the result to the corresponding `pte`. This establishes a new page mapping. We use `a` as the loop variable, initializing it to `va` incremented by `PGSIZE` each iteration until it equals `va + size`. Each iteration establishes one page mapping, thereby mapping the entire virtual memory range.

`uvmcreate()` creates a new user-level page table. The implementation is straightforward: allocate a physical memory page using `kalloc()`, then initialize it to zero using `memset()`.

`uvmunmap()` removes mappings from the page table. For each page to be removed, `walk()` translates the virtual address to obtain the PTE containing the physical address. If the PTE itself is invalid, indicating the mapping does not exist, it is skipped using `continue`. If the physical memory needs to be freed, `kfree()` is called to reclaim it. Finally, the entire PTE is overwritten with zeros to complete the removal.

`uvmalloc()` differs from `mappages()` in two key ways. First, it does not require page-aligned addresses; `PGROUNDUP` handles alignment. Second, it allocates memory before establishing mappings. In essence, this function forms the core of the `sbrk()` system call.

`uvmdealloc()` serves to shrink a process's size, indistinguishable from removing page table mappings. It is essentially another form of `uvmunmap()`, and its implementation reflects this.

```c
void
freewalk(pagetable_t pagetable)
{
  // There are 2^9 = 512 PTEs in a page table.
  for(int i = 0; i < 512; i++){
    pte_t pte = pagetable[i];
    if((pte & PTE_V) && (pte & (PTE_R|PTE_W|PTE_X)) == 0){
      // this PTE points to a lower-level page table.
      uint64 child = PTE2PA(pte);
      freewalk((pagetable_t)child);
      pagetable[i] = 0;
    } else if(pte & PTE_V){
      panic("freewalk: leaf");
    }
  }
  kfree((void*)pagetable);
}

```

`freewalk()` is quite interesting. It's a recursive function designed to clear and reclaim all PTEs within an entire page table, including all associated child page tables. First, for each PTE, we check if it's valid and lacks read, write, or execute permissions. An invalid PTE indicates no need for clearance; if it possesses any of these permissions, it signifies an L0-level page table where the PTE corresponds to physical memory and should not be reclaimed. After identifying the target, it recursively reclaims all subordinate page tables associated with this PTE, finally setting the PTE to 0 to clear the mapping.

The difference between `uvmfree()` and `uvmunmap()` mirrors that between `uvmalloc()` and `mappages()`. `uvmunmap()` only clears the mapping without reclaiming memory and requires address alignment. In contrast, `uvmfree()` both clears the mapping and reclaims memory, without requiring address alignment.

`uvmcopy()` copies memory from the parent process to the child process, used to implement `kfork()`. This lab will have you implement a more efficient fork based on Copy on Write. This function is lengthy, so we'll analyze it line by line:

```c
int
uvmcopy(pagetable_t old, pagetable_t new, uint64 sz)
{
  pte_t *pte;
  uint64 pa, i;
  uint flags;
  char *mem;

  for(i = 0; i < sz; i += PGSIZE){
    if((pte = walk(old, i, 0)) == 0)
      continue;   // page table entry hasn't been allocated
    if((*pte & PTE_V) == 0)
      continue;   // physical page hasn't been allocated
    pa = PTE2PA(*pte);
    flags = PTE_FLAGS(*pte);
    if((mem = kalloc()) == 0)
      goto err;
    memmove(mem, (char*)pa, PGSIZE);
    if(mappages(new, i, PGSIZE, (uint64)mem, flags) != 0){
      kfree(mem);
      goto err;
    }
  }
  return 0;

 err:
  uvmunmap(new, 0, i / PGSIZE, 1);
  return -1;
}
```

The `old` parameter represents the parent process's page table, `new` is the child process's page table, and `sz` is the size to be copied. Since page table operations operate in page units, the `i` variable in the for loop increments by `PGSIZE` each iteration until reaching the target `sz`. The `walk()` function locates the parent process's PTE. If the PTE is empty or invalid, the child process's page table also does not require this PTE, so we skip it with `continue`. The `PTE2PA` macro and `PTE_FLAGS` macro from `riscv.h` extract the physical address and flags from the PTE, which are used when mapping the child process's page table. The child process's memory is independent of the parent's. Therefore, for each page valid in the parent process, we must allocate a new page of physical memory using `kalloc()` to store the copied data. Here, a `goto` statement jumps to the error handling code. While using `goto` is generally considered bad practice, it is acceptable in simple logic scenarios. In fact, the Linux kernel also contains numerous `goto` statements. `goto err` indicates a copying error, such as allocation failure in `kalloc()`. Upon successful allocation, `memmove()` copies data from the valid physical page in the parent process to the newly allocated physical page in the child process. `mappages()` then completes the virtual memory mapping. If `mappages()` fails, the allocated physical memory must be reclaimed with `kfree()` to prevent memory leaks. Then, a `goto` statement jumps to the error handling code, which essentially removes the mapping and directly returns a negative number to indicate an error.

`uvmclear()` invalidates a PTE in User space. This function is used to create stack protection pages to prevent stack overflows. The core statement is `*pte &= ~PTE_U`, which sets the PTE_U bit of the PTE to 0.

The subsequent `copyout()` and `copyin()` functions are special cases spanning both User and Supervisor modes, designed to transfer data between these two spaces. The "out" and "in" in their names reflect kernel-centric terminology: `copyout` copies data from the kernel to user space, while `copyin` copies data from user space into the kernel. Let's analyze line by line:

```c
int
uvmcopy(pagetable_t old, pagetable_t new, uint64 sz)
{
  pte_t *pte;
  uint64 pa, i;
  uint flags;
  char *mem;

  for(i = 0; i < sz; i += PGSIZE){
    if((pte = walk(old, i, 0)) == 0)
      continue;   // page table entry hasn't been allocated
    if((*pte & PTE_V) == 0)
      continue;   // physical page hasn't been allocated
    pa = PTE2PA(*pte);
    flags = PTE_FLAGS(*pte);
    if((mem = kalloc()) == 0)
      goto err;
    memmove(mem, (char*)pa, PGSIZE);
    if(mappages(new, i, PGSIZE, (uint64)mem, flags) != 0){
      kfree(mem);
      goto err;
    }
  }
  return 0;

 err:
  uvmunmap(new, 0, i / PGSIZE, 1);
  return -1;
}
```
In the parameters, `old` is the parent process's page table, `new` is the child process's page table, and `sz` is the size to be copied. First, page table operations operate on memory in page units, so in the for loop, `i` increments by `PGSIZE` each time until it reaches the target `sz`. The `walk()` function locates the parent process's PTE. If the PTE is empty or invalid, the child process's page table also does not require this PTE, so we skip it directly with `continue`. The `PTE2PA` macro and `PTE_FLAGS` macro from `riscv.h` extract the physical address and flags from the PTE, which are used when mapping the child process's page table. The child process's memory is independent of the parent's. Therefore, for each page valid in the parent process, we must allocate a new page of physical memory using `kalloc()` to store the copied data. Here, a `goto` statement jumps to the error handling code. While using `goto` is generally considered bad practice, it is acceptable in simple logic scenarios. In fact, the Linux kernel also contains numerous `goto` statements. `goto err` indicates a copying error, such as allocation failure in `kalloc()`. Upon successful allocation, `memmove()` copies data from the valid physical page in the parent process to the newly allocated physical page in the child process. `mappages()` then completes the virtual memory mapping. If `mappages()` fails, the allocated physical memory must be reclaimed with `kfree()` to prevent memory leaks. Then, a `goto` statement jumps to the error handling code, which essentially removes the mapping and directly returns a negative number to indicate an error.

`uvmclear()` invalidates a PTE in User space. This function is used to create stack protection pages to prevent stack overflows. The core statement is `*pte &= ~PTE_U`, which sets the PTE_U bit of the PTE to 0.

The subsequent `copyout()` and `copyin()` functions are special cases spanning both User and Supervisor modes, designed to transfer data between these two spaces. The "out" and "in" in their names reflect kernel-centric terminology: `copyout` copies data from the kernel to user space, while `copyin` copies data from user space into the kernel. Let's analyze line by line:

```c
int
copyout(pagetable_t pagetable, uint64 dstva, char *src, uint64 len)
{
  uint64 n, va0, pa0;
  pte_t *pte;

  while(len > 0){
    va0 = PGROUNDDOWN(dstva);
    if(va0 >= MAXVA)
      return -1;

    pa0 = walkaddr(pagetable, va0);
    if(pa0 == 0) {
      if((pa0 = vmfault(pagetable, va0, 0)) == 0) {
        return -1;
      }
    }

    pte = walk(pagetable, va0, 0);
    // forbid copyout over read-only user text pages.
    if((*pte & PTE_W) == 0)
      return -1;

    n = PGSIZE - (dstva - va0);
    if(n > len)
      n = len;
    memmove((void *)(pa0 + (dstva - va0)), src, n);

    len -= n;
    src += n;
    dstva = va0 + PGSIZE;
  }
  return 0;
}

```

`va0` is the target virtual address rounded down, and `pa0` is the target physical address corresponding to the translated `va0`. If `pa0` is 0, it indicates an issue with `walkaddr()`. We then call `vmfalut()`, which implements lazy allocation, to allocate a new memory page and establish the mapping. Note that while `uvmmaloc()` performs similar tasks, its use here would be cumbersome. Next, `walk()` locates the PTE corresponding to the target physical address. It checks whether the PTE is writable; if not, an error occurs and the function returns immediately. The most critical part follows. `dstva - va0` represents the distance between the target virtual address and the start of its page. Subtracting `PGSIZE` from this yields `n`, the maximum writable size for this page. If `n` exceeds `len`, the entire page can accommodate the write, so the final write size becomes `len`. If `n` is less than or equal to `len`, the page cannot accommodate the entire write. Writing must continue on the next page. Therefore, `n` bytes are written to complete the current page, then the process jumps to the next `while` loop to continue writing. Here, "write" refers to `memmove()`: copying kernel data starting from `src` into user physical memory starting at `pa0 + (dstva - va0)`. The final three statements prepare for continuing the write operation on the next page in the subsequent loop.

The implementations of `copyin()` and `copyout()` are largely similar, differing only in certain checks, which are not elaborated upon here.

`vmfault()` is a function added in the 2025 version to implement delayed allocation. Previously, it was assigned as a lab for students to implement themselves. Its implementation is similar to `uvmalloc()`: it first allocates memory, initializes it to zero, and establishes a mapping. However, here it only allocates one page of memory, precisely to handle the page fault.

`ismapped()` is a helper function used to determine whether a virtual address is mapped. However, I consider this implementation redundant. The last two lines could be simplified to:

```c
return *pte & PTE_V;
```

With this, the analysis of vm.c is complete. You should now grasp fundamental OS memory management techniques. This course's labs will guide you to implement more advanced mechanisms like superpages and copy-on-write. Only by independently completing these tasks will you truly master the essence of memory management.
