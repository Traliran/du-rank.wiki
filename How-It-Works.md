# How It Works

### Architecture Overview

`du-rank` is designed around three core principles: minimal memory usage, fast POSIX filesystem traversal, and non-blocking depth-first scanning.

#### 1. Min-Heap Memory Optimization
Traditional directory analyzers store the entire file tree in memory before sorting, which can easily consume hundreds of megabytes on large systems. 

`du-rank` maintains two **Min-Heaps** (one for directories, one for files) capped strictly at $N$ elements (default: 10). During directory traversal:
* If a directory or file is smaller than the current minimum in the heap, it is immediately discarded.
* If it is larger, the smallest entry in the heap is replaced and re-sifted down.
This guarantees **$O(1)$ memory growth** regardless of filesystem size.

#### 2. Accurate Block Allocation
Standard `st_size` reporting in file attributes can be misleading due to sparse files, unallocated clusters, or system overhead. `du-rank` inspects `st_blocks` (512-byte blocks)

This reflects true physical disk usage matching standard tools like `du`.

#### 3. Virtual Filesystem Isolation
When performing system-wide scans (`--allsys`), pseudo filesystems like `/proc`, `/sys`, `/dev`, and `/run` are automatically ignored to prevent virtual file loops and kernel IPC hangs.