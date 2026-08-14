# Welcome to the du-rank Wiki

**du-rank** is a tiny, zero-dependency, single-file CLI disk usage analyzer written in standard C (C99/POSIX). It inspects directories recursively and ranks the largest folders and files on your system.

---

### Key Highlights
* **Zero External Dependencies**: Built strictly with standard POSIX C libraries (`sys/stat.h`, `dirent.h`, etc.).
* **Constant Memory Footprint**: Uses a **Min-Heap** data structure to keep track of only the Top N entries, making it safe to run on multi-terabyte drives.
* **Accurate Disk Usage**: Calculates actual disk allocation via `st_blocks * 512`, representing real space consumed rather than apparent file size.
* **Terminal-Aware UI**: Automatically disables ANSI color codes when piped to other utilities or scripts.

---

### Quick Navigation
* [[Building and Installation]]
* [[Usage Guide]]
* [[How It Works]]