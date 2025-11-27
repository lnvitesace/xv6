---
title: Introduction
layout: home
nav_order: 1
---
# Introduction

*By Zerui Wu*

[6.828](https://pdos.csail.mit.edu/6.828) (6.s081, 6.1810) is MIT's renowned operating systems course. The RISC-V-based xv6 serves as its teaching operating system. Its distinction from another mainstream teaching OS, Pintos, lies in its streamlined efficiency—a single person can review the entire source code and effortlessly establish connections between different modules. While numerous online resources exist for analyzing this course's labs, few offer systematic dissections of xv6's source code. Relying solely on the [xv6 book](https://pdos.csail.mit.edu/6.828/2025/xv6/book-riscv-rev5.pdf) and code comments makes achieving a comprehensive understanding challenging. I've decided to write a line-by-line analysis of the xv6 source code, striving to clarify the relationships between different modules—this serves not only as essential preparation for completing the lab but also as an excellent opportunity to understand operating systems from the ground up.

The source code repository is [https://github.com/mit-pdos/xv6-riscv](https://github.com/mit-pdos/xv6-riscv), which is updated annually for the current year's course. This article will use the 2025 source code as its reference. based on commit [2ce32bd](https://github.com/mit-pdos/xv6-riscv/commit/2ce32bd189f259897f1823dc92bb33e14eb5a91e). and its [PDF version](https://pdos.csail.mit.edu/6.828/2025/xv6/xv6-src-booklet-rev5.pdf) is also based on this revision. This version was newly revised just before the course began and contains several errors, though these do not affect understanding the kernel's operational principles. Additionally, to focus more on core concepts, this article will omit certain sanity checks.

We will start with fundamental definitions, understand the OS boot process through high-level abstractions, and ultimately delve into the implementation details of each file module within the kernel directory. This document emphasizes implementation over concepts, thus requiring a foundation in operating systems and RISC-V assembly language. If you are currently learning this course, it is recommended to follow the pace and attempt to understand the code first, using this document as a dictionary—consult it when encountering confusion, as it may offer some insights.

Chapter 1: Misc ✅ Completed\
Chapter 2: Boot ✅ Completed\
Chapter 3: Memory ✅ Completed\
Chapter 4: Traps ✅ Completed\
Chapter 5: Processes ✅ Completed\
Chapter 6: Devices 🖊️ In Progress...\
Chapter 7: File System 🖊️ In Progress...

