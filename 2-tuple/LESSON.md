## Introduction

Just like lists are dynamic arrays, tuples are static arrays in Python. This means that a size of a tuple is fixed. It 
cannot be resized after creation, unlike lists. 

**Prerequisite**: Please read the lesson in `1-lists` before reading this lesson as this lesson contains majority of
topics from that lesson.

### Internal representation of a tuple

Just like a list, a tuple object also stores pointers to its elements. Beyond that, a tuple also stores bookkeeping fields
like the length of the object, the type of the object, and so on, just like a list.

```python
import ctypes

t = (1, "test", 2.5)
read = lambda offset: ctypes.c_ssize_t.from_address(id(t) + offset).value   # 8 bytes at id(t) + offset

print(f"refcount @ {hex(id(t) + 0)}: {read(0)}")
print(f"type     @ {hex(id(t) + 8)}: {hex(read(8))}  id(tuple) = {hex(id(tuple))}")
print(f"length   @ {hex(id(t) + 16)}: {read(16)}  len(t) = {len(t)}")
print(f"hash     @ {hex(id(t) + 24)}: {read(24)}  hash(t) = {hash(t)}")
for i in range(len(t)):
    offset = 32 + i * 8
    print(f"slot {i}   @ {hex(id(t) + offset)}: {hex(read(offset))}  id(t[{i}]) = {hex(id(t[i]))}")

# Output
# refcount @ 0x102df6980: 2
# type     @ 0x102df6988: 0x103962620  id(tuple) = 0x103962620
# length   @ 0x102df6990: 3  len(t) = 3
# hash     @ 0x102df6998: 1758555752467964434  hash(t) = 1758555752467964434
# slot 0   @ 0x102df69a0: 0x103986318  id(t[0]) = 0x103986318
# slot 1   @ 0x102df69a8: 0x102c43a50  id(t[1]) = 0x102c43a50
# slot 2   @ 0x102df69b0: 0x102d18710  id(t[2]) = 0x102d18710
```
From the code above, we can clearly see that the tuple object also stores similar bookkeeping fields as a `list`. The
difference is in the `hash` field stored at address `0x102df6998`. For a `list`, this exact address (at 24 byte offset) 
stores the pointer to the array which contains the memory addresses of where the list elements are stored. A `list` object needs to 
store this because during a resize + move operation of a list, this address can change and the array which stores memory
addresses of elements can move to a different memory address altogether. That's not an issue for tuples because tuples
are immutable by nature.

### Memory Allocation

A tuple is extremely efficient when it comes to memory allocation in comparison to a `list`. We saw how a `list` overallocates
memory to optimize for the resize + move operation. But a tuple doesn't need to worry about resizing at all. It never 
overallocates capacity and only reserves the memory necessary to store all its elements. This is evident from the graph below:

![TupleVsListAllocation](tuple-vs-list-overallocation-graph.png)

One could argue that for a list of 90K elements, the overallocation for a `list` is just by ~100K bytes which is 0.1MB. 
In modern machines, this overage is negligible. But this quickly adds up when you are writing performant code and storing
long lists or tuples in memory, especially related to use cases involving huge amounts of data.

### Memory Caching

Python frees an object when its reference count (the first 8 bytes of `list` and `tuple`) drops to 0. However, for tuples 
of length 1–20, CPython doesn't completely free the memory block. It stores that block on a free list for that tuple length 
(up to 2,000 memory blocks per tuple length are stored). The next tuple of the same length reuses one of those blocks 
directly from the free list, skipping the allocation step where Python has to ask the allocator for memory. This allocation 
step can be costly as the allocator can in-turn ask the operating system for memory if it doesn't have any free memory left.

Let's see where Python actually gets memory when it creates a new object. There are three layers, and each one is used 
only when the layer above it can't help:

```
  t = tuple(items)                        your code needs a 20-item tuple (208 bytes)
        │
        ▼
  1. Free list                            is a freed tuple of the same length cached? reuse it
        │                                 
        ▼  nothing cached
  2. Python's allocator (pymalloc)        hand out a free block from memory Python already holds
        │                                 (code inside the Python process, takes a few nanoseconds)
        ▼  no free block left
  3. Operating system (the kernel)        give Python a new 1 MB chunk of memory, called an arena
                                          (a system call into the kernel, much slower)
```

Python asks the operating system for memory only when its allocator runs out of free blocks, in 1 MB chunks at a time.
When an object is freed its block goes back to Python's allocator so it can be reused.

```python
import os, re, sys, tempfile, tracemalloc


def free_list(n):
    """How many tuples of length n are cached on the free list ("none" if that length has no free list)."""
    with tempfile.TemporaryFile() as f:
        saved = os.dup(2)                                  # keep a copy of the real stderr
        os.dup2(f.fileno(), 2)                             # point stderr at the temp file
        sys._debugmallocstats()                            # prints its report to stderr, so into the file
        os.dup2(saved, 2)                                  # point stderr back at the real one
        os.close(saved)                                    # the copy is no longer needed
        f.seek(0)
        found = re.search(rf"(\d+) free {n}-sized PyTupleObjects", f.read().decode())
    return found[1] if found else "none"


traced = lambda: tracemalloc.get_traced_memory()[0]        # bytes currently handed out by Python's allocator

def demo(n):                                               # a function, so a and b are local variables
    items = list(range(n))
    drain = [tuple(items) for _ in range(2_001)]           # use up any tuples of this length Python already cached
    tracemalloc.start()
    print(f"tuple, {n} items     (allocator = bytes taken from Python's allocator so far)")
    used = 0
    print(f"  start          allocator: {used:>3} bytes | free list: {free_list(n)}")
    before = traced(); a = tuple(items); used += traced() - before
    print(f"  1st creation   allocator: {used:>3} bytes | free list: {free_list(n)}")
    before = traced(); del a;            used += traced() - before
    print(f"  after del      allocator: {used:>3} bytes | free list: {free_list(n)}")
    before = traced(); b = tuple(items); used += traced() - before
    print(f"  2nd creation   allocator: {used:>3} bytes | free list: {free_list(n)}")
    tracemalloc.stop()

demo(15)
demo(19)
demo(20)
demo(21)


# Output
# tuple, 15 items     (allocator = bytes taken from Python's allocator so far)
#   start          allocator:   0 bytes | free list: 0
#   1st creation   allocator: 168 bytes | free list: 0
#   after del      allocator: 168 bytes | free list: 1
#   2nd creation   allocator: 168 bytes | free list: 0
# tuple, 19 items     (allocator = bytes taken from Python's allocator so far)
#   start          allocator:   0 bytes | free list: 0
#   1st creation   allocator: 200 bytes | free list: 0
#   after del      allocator: 200 bytes | free list: 1
#   2nd creation   allocator: 200 bytes | free list: 0
# tuple, 20 items     (allocator = bytes taken from Python's allocator so far)
#   start          allocator:   0 bytes | free list: 0
#   1st creation   allocator: 208 bytes | free list: 0
#   after del      allocator: 208 bytes | free list: 1
#   2nd creation   allocator: 208 bytes | free list: 0
# tuple, 21 items     (allocator = bytes taken from Python's allocator so far)
#   start          allocator:   0 bytes | free list: none
#   1st creation   allocator: 216 bytes | free list: none
#   after del      allocator:   0 bytes | free list: none
#   2nd creation   allocator: 216 bytes | free list: none
```
The code above demonstrates this clearly. Let's go through the output step-by-step.

**Tuples with 20 or fewer items (has a free list):**

The example in the table is for a 20-item tuple.

| Step         | Allocator | Free list | What happened                                               |
|--------------|-----------|-----------|-------------------------------------------------------------|
| start        | 0         | 0         | Nothing cached.                                             |
| 1st creation | 208       | 0         | Nothing cached, so the tuple came from the allocator.       |
| after del    | 208       | 1         | The tuple was freed, but its block went onto the free list. |
| 2nd creation | 208       | 0         | The new tuple took the block off the free list.             |

**21-item tuple (no free list):**

| Step         | Allocator | Free list | What happened                                                                                                |
|--------------|-----------|-----------|--------------------------------------------------------------------------------------------------------------|
| 1st creation | 216       | none      | From the allocator.                                                                                          |
| after del    | 0         | none      | The block went straight back to the allocator.                                                               |
| 2nd creation | 216       | none      | Since there is no free list, the memory block is not cached. The allocator had to be asked for memory again. |

Because we are not asking the allocator for memory, we save time when creating a new tuple from the cached memory block.

```python
import gc, time

items = list(range(20))
N, RUNS = 2_000, 20                        # the free list holds up to 2,000 tuples of each length

def create_tuples():
    start = time.perf_counter_ns()
    batch = [tuple(items) for _ in range(N)]
    return time.perf_counter_ns() - start, batch

gc.disable()                               # keep the garbage collector out of the timings
batch = [tuple(items) for _ in range(N)]
del batch                                  # fill the free list with 2,000 tuples of 20 items
from_free_list = from_allocator = 0

for _ in range(RUNS):
    ns, batch = create_tuples()            # all 2,000 come off the free list
    from_free_list += ns
    del batch                              # all 2,000 go back onto the free list
    drain = [tuple(items) for _ in range(N)]   # empty the free list
    ns, batch = create_tuples()            # all 2,000 need memory from the allocator
    from_allocator += ns
    del batch, drain                       # free list is full again

alloc, free = from_allocator / RUNS, from_free_list / RUNS
print(f"from the allocator: {alloc / N:.1f} ns per tuple, {alloc / 1000:.1f} µs for {N:,} tuples")
print(f"from the free list: {free / N:.1f} ns per tuple, {free / 1000:.1f} µs for {N:,} tuples")
print(f"saved: {(alloc - free) / N:.1f} ns per tuple, {(alloc - free) / 1000:.1f} µs for {N:,} tuples")

# Output
# from the allocator: 42.3 ns per tuple, 84.5 µs for 2,000 tuples
# from the free list: 36.5 ns per tuple, 73.0 µs for 2,000 tuples
# saved: 5.8 ns per tuple, 11.6 µs for 2,000 tuples
```

For creating a single tuple, the time savings are negligible, about 6ns which may seem like nothing, but they add up
if you're running a program in a continuous loop which needs to constantly delete and re-create new tuples. The table below
shows us that for 100M such operations in a program, you can save ~0.5s with this mechanism. 

| Operations  | Time with the allocator (~42 ns each) | Time with the free list (~37 ns each) | Saved by the free list    |
|-------------|---------------------------------------|---------------------------------------|---------------------------|
| 2,000       | 84 µs                                 | 73 µs                                 | **~11 µs**                |
| 1 million   | 42 ms                                 | 37 ms                                 | **~5.5 ms** (4.9–5.8 ms)  |
| 100 million | 4.2 s                                 | 3.7 s                                 | **~0.55 s** (0.49–0.58 s) |

## References

- *High Performance Python*, 3rd ed., by Micha Gorelick and Ian Ozsvald (O’Reilly). Copyright 2025 Micha Gorelick and
  Ian Ozsvald, 978-1-098-16596-3.