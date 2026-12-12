# HeapManagement
This C code showcases a custom memory allocation system employing the First Fit algorithm.Employing linked lists, it efficiently allocates and deallocates variable-sized memory blocks using malloc and free functions, adhering to the First Fit strategy.

## Overview

This project implements a basic dynamic memory allocator in C using a **Free List** data structure. It demonstrates how memory can be allocated, deallocated, and managed manually without relying on standard functions such as `malloc()` and `free()` for individual allocation requests.

The allocator manages a predefined memory region and maintains a linked list of available memory blocks.

## Features

- **Memory Initialization:** Creates a memory pool for allocation.
- **First Fit Allocation:** Searches the free list for the first block large enough to satisfy a request.
- **Block Splitting:** Splits a larger free block when only part of it is required.
- **Memory Deallocation:** Returns previously allocated blocks to the free list.
- **Memory Coalescing:** Merges adjacent free blocks to reduce fragmentation.

## How It Works

The allocator uses a linked list of memory blocks. Each block contains:

- `size`: The size of the memory block.
- `is_free`: Indicates whether the block is available.
- `next`: Pointer to the next block.

### Allocation

1. The allocator searches the free list.
2. It finds the first block with sufficient space.
3. If the block is larger than required, it may split the block.
4. The requested memory is marked as allocated.

### Deallocation

1. The allocated block is returned to the free list.
2. The free list is traversed to maintain block ordering.
3. Adjacent free blocks are merged to reduce fragmentation.

## Technologies Used

- **Programming Language:** C
- **Concepts:** Dynamic Memory Allocation, Linked Lists, Pointers, Structures, First Fit Algorithm, Memory Management

## Compilation and Execution

Make sure a C compiler such as GCC is installed.

Compile the program:

```bash
gcc main.c -o memory_allocator
```

Run the program:

```bash
./memory_allocator
```

On Windows:

```bash
memory_allocator.exe
```

## Learning Objectives

- Understand how dynamic memory allocation works internally.
- Learn how free lists manage available memory.
- Understand the First Fit allocation strategy.
- Practice pointer manipulation and linked-list operations.
- Explore memory fragmentation and block coalescing.

## Future Improvements

- Implement Best Fit and Worst Fit allocation strategies.
- Add memory alignment support.
- Improve error handling for invalid deallocation requests.
- Add memory usage statistics.
- Implement additional fragmentation-management techniques.

## Author

**Meet Khandelwal**

---
