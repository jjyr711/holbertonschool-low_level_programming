# Memory Maps Analysis — Task 0 (AI Memory Visualizer)

## 1. Stack vs. Heap Memory & Lifetimes
- **Stack Memory**: Stores local variables, function parameters, and call frames. Memory is reclaimed automatically when a function returns, so pointers referencing stack variables become dangling once that frame exits.
- **Heap Memory**: Allocated dynamically (e.g., `malloc`/`calloc`) and persists until explicitly released with `free` or the process exits. Failing to `free` causes a memory leak; freeing twice or using memory after `free` causes undefined behavior.

## 2. Pointer Aliasing & Ownership
- **Aliasing** occurs when two or more pointers hold addresses pointing to the same memory location (or overlapping regions).
- **Ownership** defines which pointer/component is responsible for freeing a heap allocation and ensuring no alias accesses it afterward.

## 3. Critical Review & Correction of AI Output
- **AI Claim (Incorrect / Incomplete)**: AI suggested that copying a pointer (`ptr2 = ptr1;`) creates an independent copy of the underlying data and that freeing `ptr1` does not affect `ptr2`.
- **Why It Is Wrong**: Assigning `ptr2 = ptr1` copies the *address* (creating an alias), not the data itself. Once `free(ptr1)` runs, the heap block is released; `ptr2` becomes a dangling pointer, and dereferencing `ptr2` causes a use-after-free bug or segmentation fault.
- **Correction**: Track all aliases sharing the same heap address, designate a single clear owner for `free(...)`, set aliases to `NULL` after freeing, and verify lifetime state at each step.
  
