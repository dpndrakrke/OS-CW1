# 🧵 Operating Systems — Scheduling, IPC & Synchronization

Operating-systems coursework written in **C**, covering three core OS topics with runnable demos for both **Linux** and **Windows**.

## Contents

### 1. CPU scheduling algorithms
Simulations of the classic scheduling algorithms, each in Linux and Windows versions:

| Algorithm | Linux | Windows |
|---|---|---|
| First-Come-First-Served | `fcfs_linux.c` | `fcfs_windows.c` |
| Shortest Job First | `sjf_linux.c` | `sjf_windows.c` |
| Round Robin | `rr_linux.c` | `rr_windows.c` |
| Priority Scheduling | `ps_linux.c` | `ps_windows.c` |

`LinuxSchedulingDemonstration1.c` is an additional scheduling demonstration.

### 2. Inter-process communication
`bank_ipc_3proc_linux.c` — three processes communicating through **pipes**.

### 3. Synchronization
A bank-transaction example showing what happens **with and without** synchronization (race conditions):

- `bank_sync_linux.c` / `bank_sync_windows.c` — synchronized (correct)
- `bank_unsync_linux.c` / `bank_unsync_windows.c` — unsynchronized (shows the race)

## Build & run

**Linux:**
```bash
gcc -O2 -pthread fcfs_linux.c -o fcfs
./fcfs
```

**Windows (MinGW / MSYS2):**
```bash
gcc -O2 fcfs_windows.c -o fcfs.exe
fcfs.exe
```

(Each file's header comment lists its exact build command.)

## What it demonstrates

- How different scheduling policies affect waiting and turnaround time
- Process creation and IPC with pipes
- Race conditions and why synchronization matters

## License

[MIT](LICENSE)
