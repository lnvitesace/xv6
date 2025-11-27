---
title: Misc
layout: page
nav_order: 2
---

# Misc

This section contains definitions and implementations of commonly used functions that will be frequently referenced later, hence its placement as the first chapter.
## types.h

```c
typedef unsigned int   uint;
typedef unsigned short ushort;
typedef unsigned char  uchar;

typedef unsigned char uint8;
typedef unsigned short uint16;
typedef unsigned int  uint32;
typedef unsigned long uint64;

typedef uint64 pde_t;
```

These definitions are for ease of memory. Native C does not have a `uint` data type, so we explicitly define `unsigned int` and `unsigned long` as `uint32`, `uint64`, etc., for convenience in later use. The `u` denotes `unsigned`, while the number following `int` indicates the type size—e.g., `uint64` represents a 64-bit unsigned integer. Their purpose extends beyond simple numeric representation; `uint64` is frequently used for addresses and page tables. You'll encounter them frequently in subsequent source code.

## riscv.h

From `#ifndef __ASSEMBLER__` (line 1) to `#endif` (line 350), the file can be divided into two parts:

1. Encapsulating common assembly instructions into C functions
2. Register-related masks

Take the first function `r_mhartid()` as an example:

```c
static inline uint64
r_mhartid()
{
  uint64 x;
  asm volatile(“csrr %0, mhartid” : “=r” (x) );
  return x;
}
```

We define them as `static` to avoid linker errors caused by multiple definitions during linking. We define them as `inline` to eliminate function call overhead, which is evident for assembly instructions. The `volatile` keyword is used when calling assembly instructions to instruct the compiler not to optimize or reorder these commands. In this file, many assembly commands begin with `csr`, a special RISC-V instruction denoting Control and Status Register. These are privileged instructions executed in kernel space. The two most common privileged instructions are `csrr` and `csrw`, where the suffixes `r` and `w` stand for “read” and “write” respectively. Specifically for this instruction:

```c
asm volatile("csrr %0, mhartid" : "=r" (x) );
```

* `csrr %0, mhartid` – RISC-V instruction; copies the value of the CSR mhartid (machine hart ID) into register operand %0.
* `%0` – Placeholder for the first output operand (x).
* `: “=r” (x)` – Output constraint: `“=r”` indicates an output operand, storing the result in a general-purpose register and mapping it to C variable x. The assembler selects the register; after instruction execution, the compiler copies the register's value into x.

In summary, this function returns the machine's hart ID, a sequence number used to distinguish different cores within a multi-core CPU.

Next, consider the series of masks defined after the function:

```c
// Machine Status Register, mstatus

#define MSTATUS_MPP_MASK (3L << 11) // previous mode.
#define MSTATUS_MPP_M (3L << 11)
#define MSTATUS_MPP_S (1L << 11)
#define MSTATUS_MPP_U (0L << 11)
```
What do these masks represent? Not only in riscv.h, but many masks defined in other files are related to RISC-V CPU privileged instructions. We can refer to the [RISC-V privileged architecture manual](https://drive.google.com/file/d/17GeetSnT5wW3xNuAHI95-SI1gPGd5sJ_/view?usp=drive_link) to find answers. The comments indicate these masks pertain to the `mstatus` register. Searching the manual for `mstatus` reveals Section 3.1.6 on page 29, which describes the `mstatus` register structure:
![manual_mstatus](./manual_mstatus.png)
Bit 11 represents MPP[1:0]. This matches the mask name `MSTATUS_MPP_MASK`, confirming we're in the right place—these masks are used to read or write the MPP value in the `mstatus` register. The first mask is for reading. When bitwise ANDed with the register value, it yields the MPP value—the CPU's previous operating mode. The subsequent three masks are typically used to manually alter the register value. The mask definitions clearly indicate the meaning of MPP:

* When MPP is set to 00, the CPU is in User Mode.
* When MPP is set to 01, the CPU is in Supervisor Mode.
* When MPP is set to 11, the CPU is in Machine Mode.

Machine Mode only occurs during startup. In fact, these masks only appear in `start.c`, and we'll encounter them again when analyzing that file.

When encountering CSR registers later, their functions will be directly described. For detailed explanations, refer to the [RISC-V Privileged Architecture Manual](https://drive.google.com/file/d/17GeetSnT5wW3xNuAHI95-SI1gPGd5sJ_/view?usp=drive_link).

Almost all subsequent definitions follow a similar pattern. Functions prefixed with `r_` followed by a register name read the value from that register, while functions prefixed with `w_` followed by a register name write to it. The `#define` masks specify special values for reading or writing specific parts of a register. We'll delve into these in more detail when we encounter them later.

Special values related to memory are defined after `#endif`.

> Understanding these definitions requires familiarity with Chapter 3, “Page Tables,” in the [xv6 book](https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf).

```c
#define PGSIZE 4096 // bytes per page
#define PGSHIFT 12  // bits of offset within a page

#define PGROUNDUP(sz)  (((sz)+PGSIZE-1) & ~(PGSIZE-1))
#define PGROUNDDOWN(a) (((a)) & ~(PGSIZE-1))

#define PTE_V (1L << 0) // valid
#define PTE_R (1L << 1)
#define PTE_W (1L << 2)
#define PTE_X (1L << 3)
#define PTE_U (1L << 4) // user can access

// shift a physical address to the right place for a PTE.
#define PA2PTE(pa) ((((uint64)pa) >> 12) << 10)

#define PTE2PA(pte) (((pte) >> 10) << 12)

#define PTE_FLAGS(pte) ((pte) & 0x3FF)

// extract the three 9-bit page table indices from a virtual address.
#define PXMASK          0x1FF // 9 bits
#define PXSHIFT(level)  (PGSHIFT+(9*(level)))
#define PX(level, va) ((((uint64) (va)) >> PXSHIFT(level)) & PXMASK)

// one beyond the highest possible virtual address.
// MAXVA is actually one bit less than the max allowed by
// Sv39, to avoid having to sign-extend virtual addresses
// that have the high bit set.
#define MAXVA (1L << (9 + 9 + 9 + 12 - 1))
```
* `PGSIZE` is the page size. In xv6, the page size is 4096 bytes.
* `PGSHIFT` is the page offset, set to 12 because 2^12 = 4096.
* `PGROUNDUP(sz)` rounds `sz` up to the nearest page boundary (4KB). If `sz` is already page-aligned, it remains unchanged; otherwise, it jumps to the smallest multiple of 4096 that is greater than or equal to `sz`. By definition, `PGSIZE - 1` is `0xfff`. Adding this to `sz` resolves rounding issues, as any value within a page will jump to the next page with a larger address when this value is added. The value of `PGSIZE - 1` is `0xfffff000`. Performing a bitwise AND operation with this value rounds `sz` down to this page boundary, which is precisely what `PGROUNDDOWN` does.
* `PGROUNDDOWN(sz)` rounds `sz` down to the nearest page boundary (4KB). If `sz` is already page-aligned, it remains unchanged; otherwise, it jumps to the smallest multiple of 4096 less than or equal to `sz`.
* The five masks prefixed with `PTE_` represent flags in the page table, defined by RISC-V.
* `PA2PTE(pa)` converts a physical address to a PTE. It shifts `pa` left by 12 bits to round it down to a page boundary, then shifts right by 10 bits to create space for storing PTE flags, finally transforming it into a standard PTE format.
![pte](./pte.png)
* `PTE2PA` performs the inverse operation: clears the 10 flag bits, then left-shifts by 12 bits to convert the PTE into a physical address.
* `PTE_FLAGS(pte)` reads the flags of `pte`. `0x3ff` sets the lowest 10 bits to 1, then performs a bitwise AND operation with `pte` to extract its lowest 10 bits.
* `PXMASK` sets the lowest 9 bits to 1, supporting the translation of virtual addresses to physical addresses.
* `PXSHIFT(level)` is a shift value used to extract the 9-bit address corresponding to the virtual address level. For any virtual address, the lowest 12 bits (`PGSHIFT`) represent the offset. Regardless of their value, they remain within the same page. Levels 0, 1, and 2 correspond to the L0, L1, and L2 portions of the virtual address.
  * When level is 0, `PXSHIFT(0)` yields 12 + 0 * 9, representing the L0 least significant bit.
  * When level is 1, `PXSHIFT(1)` equals 12 + 1 * 9, representing the least significant bit of L1.
  * When level is 2, `PXSHIFT(2)` equals 12 + 2 * 9, representing the least significant bit of L2.
  ![addr_trans](./addr_trans.png)
  * `PX(level, va)` reads the value of L0, L1, or L2. It shifts the virtual address `va` right by `PXSHIFT(level)` bits, aligning its lowest 9 bits with the corresponding L register. It then performs a bitwise AND operation with `PXMASK` (whose lowest 9 bits are all 1) to retrieve the corresponding value.
* `MAXVA` is the maximum virtual address value. Its first three 9s represent the sizes of L0, L1, and L2, while 12 denotes the offset size. The reduction by one bit prevents sign extension on virtual addresses already set in the high-order bits.


## string.c
This file primarily implements functions for memory operations, all of which are already available in the standard library's string.h. However, rather than delving into the source code of the standard library—which incorporates numerous optimization techniques—examining their naive implementations offers a clearer glimpse into how they function.

## `memset`

```c
void*
memset(void *dst, int c, uint n)
{
  char *cdst = (char *) dst;
  int i;
  for(i = 0; i < n; i++){
    cdst[i] = c;
  }
  return dst;
}
```

The implementation of `memset` uses a `void *` parameter for the destination address to achieve generic functionality. We observe that the function defines a `cdst` variable treating the `dst` pointer as a `char` array, since `char` is precisely one byte in length. Assigning a value to it is equivalent to writing a single byte of data. It then uses a loop to write the value `c` to the `n` bytes following `dst`, completing the `memset` operation.

## `memcmp`

```c
int
memcmp(const void *v1, const void *v2, uint n)
{
  const uchar *s1, *s2;

  s1 = v1;
  s2 = v2;
  while(n-- > 0){
    if(*s1 != *s2)
      return *s1 - *s2;
    s1++, s2++;
  }

  return 0;
}
```

Compare the sizes of strings with equal lengths. If they are exactly equal, return 0. If `v1` is greater than `v2`, return a positive number. If `v1` is less than `v2`, return a negative number. Start comparing from the starting address. If an unequal byte is encountered, return their difference; otherwise, return 0.

## `memmove`

```c
void*
memmove(void *dst, const void *src, uint n)
{
  const char *s;
  char *d;

  if(n == 0)
    return dst;

  s = src;
  d = dst;
  if(s < d && s + n > d){
    s += n;
    d += n;
    while(n-- > 0)
      *--d = *--s;
  } else
    while(n-- > 0)
      *d++ = *s++;

  return dst;
}
```

The implementation of `memmove` considers two scenarios:

1. Overlapping memory regions
2. Non-overlapping memory regions

When regions overlap, copying proceeds backward from the last byte. Copying forward would overwrite the initial bytes of `d` with the final bytes of `s`, causing errors in `d`'s last bytes. Copying backward resolves this issue. Even if the last few bytes of `s` are overwritten, the result for `d` remains correct. When no overlap exists, this problem does not occur, so the most straightforward approach—copying forward—is adopted.

## `memcpy`

```c
void*
memcpy(void *dst, const void *src, uint n)
{
  return memmove(dst, src, n);
}
```

In the standard library implementation, `memcpy` and `memmove` differ in that `memmove` handles overlapping memory regions while `memcpy` does not. Consequently, `memcpy` is generally faster, so we typically use it when we are certain no overlap exists. However, in xv6, `memcpy` and `memmove` are identical.

## `strncmp`

```c
int
strncmp(const char *p, const char *q, uint n)
{
  while(n > 0 && *p && *p == *q)
    n--, p++, q++;
  if(n == 0)
    return 0;
  return (uchar)*p - (uchar)*q;
}
```
The only difference between it and `memcmp` is that it stops when it encounters `\0`.

## `strncpy`

```c
char*
strncpy(char *s, const char *t, int n)
{
  char *os;

  os = s;
  while(n-- > 0 && (*s++ = *t++) != 0)
    ;
  while(n-- > 0)
    *s++ = 0;
  return os;
}
```

The difference between it and `memcpy`, besides stopping when encountering `\0`, is that it does not handle overlapping memory regions.

## `safestrcpy`

```c
char*
safestrcpy(char *s, const char *t, int n)
{
  char *os;

  os = s;
  if(n <= 0)
    return os;
  while(--n > 0 && (*s++ = *t++) != 0)
    ;
  *s = 0;
  return os;
}
```

The only difference between it and `strncpy` is that it guarantees `s` is terminated with a null character.

## `strlen`

```c
int
strlen(const char *s)
{
  int n;

  for(n = 0; s[n]; n++)
    ;
  return n;
}
```

A very intuitive implementation: when `s[n]` is 0, it indicates that the loop has reached the end of the string.
