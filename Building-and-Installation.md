# Building and Installation

### Prerequisites
* Any POSIX-compliant C compiler (`gcc`, `clang`, etc.)
* `make`

---

### 1. Building from Source

Clone the repository and build using `make`:

```bash
git clone [https://github.com/YOUR_USERNAME/TrDisk.git](https://github.com/YOUR_USERNAME/TrDisk.git)
cd TrDisk
make
```

To clean up build artifacts:

```
make clean
```

### 2. System-Wide Installation

You can install the compiled binary directly to /usr/local/bin:

```
sudo make install
```
To uninstall:

```
sudo make uninstall
```

### 3. Manual Binary Setup

If you downloaded the pre-compiled binary from the Releases page:

```
chmod +x du-rank
sudo mv du-rank /usr/local/bin/
```