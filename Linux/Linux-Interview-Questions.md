# Linux Interview Questions & Answers (Easy → Medium → Hard)

A study guide for Linux / DevOps / SRE / Cloud Operations interviews.
Covers how Linux works, processes and threads, troubleshooting, storage, networking, systemd, security and scripting.
Commands are shown for RHEL/CentOS/Rocky style systems, with Ubuntu/Debian notes where they differ.

## Table of Contents

1. [Linux Basics and Boot Process](#1-linux-basics-and-boot-process)
2. [Files, Permissions and Links](#2-files-permissions-and-links)
3. [Processes and Signals](#3-processes-and-signals)
4. [Threads and Thread Handling](#4-threads-and-thread-handling)
5. [CPU, Load Average and Scheduling](#5-cpu-load-average-and-scheduling)
6. [Memory Management](#6-memory-management)
7. [Disk, Filesystem and LVM](#7-disk-filesystem-and-lvm)
8. [Networking](#8-networking)
9. [systemd and Services](#9-systemd-and-services)
10. [Logs and Monitoring Tools](#10-logs-and-monitoring-tools)
11. [Users, sudo and SSH](#11-users-sudo-and-ssh)
12. [Security: SELinux and Firewall](#12-security-selinux-and-firewall)
13. [Package Management and Patching](#13-package-management-and-patching)
14. [Shell Scripting and Text Processing](#14-shell-scripting-and-text-processing)
15. [Containers Internals: cgroups and namespaces](#15-containers-internals-cgroups-and-namespaces)
16. [Troubleshooting Scenarios](#16-troubleshooting-scenarios)
17. [Quick Command Cheat Sheet](#17-quick-command-cheat-sheet)

> Tip: In troubleshooting answers, always follow this flow: **Check symptoms → Narrow down (CPU / memory / disk / network) → Find the process → Read logs → Fix → Prevent.**

---

# 1. Linux Basics and Boot Process

## 🟢 Easy

### Q1. What is the Linux kernel and how is it different from a distribution?
- **Kernel**: the core of the OS. Manages CPU, memory, devices, filesystems and networking.
- **Distribution (distro)**: kernel + tools + package manager + defaults (RHEL, Ubuntu, Debian, SUSE).

### Q2. Explain the Linux boot process.
```
Power on
 → BIOS/UEFI (hardware check, finds boot device)
 → Bootloader (GRUB2) loads kernel + initramfs
 → Kernel starts, mounts temporary root (initramfs), detects hardware
 → Kernel mounts real root filesystem
 → Starts systemd (PID 1)
 → systemd reaches default target (multi-user / graphical)
 → Login prompt / services running
```

### Q3. What is initramfs?
A small temporary root filesystem loaded into memory with drivers (disk, LVM, RAID, encryption) the kernel needs to mount the real root filesystem.

### Q4. What is PID 1?
The first process started by the kernel. On modern systems it is **systemd**. It starts all services and adopts orphaned processes.

### Q5. What are runlevels and systemd targets?
| Old runlevel | systemd target | Meaning |
|---|---|---|
| 0 | poweroff.target | Shutdown |
| 1 | rescue.target | Single user/maintenance |
| 3 | multi-user.target | Multi-user, no GUI |
| 5 | graphical.target | GUI |
| 6 | reboot.target | Reboot |

Check/change: `systemctl get-default`, `systemctl set-default multi-user.target`.

## 🟡 Medium

### Q6. Difference between user space and kernel space? What is a system call?
- **Kernel space**: privileged, direct access to hardware.
- **User space**: normal apps, restricted.
- A **system call** (`open`, `read`, `write`, `fork`, `execve`) is the controlled doorway for a program to ask the kernel to do something. `strace` shows these calls.

### Q7. Everything is a file in Linux. What does it mean?
Devices, sockets, pipes and processes are exposed through the filesystem (`/dev/sda`, `/proc/<pid>`, `/sys`). You can use the same tools (`cat`, `read`, `write`) on them.

### Q8. Explain important directories.
| Directory | Purpose |
|---|---|
| `/` | Root of everything |
| `/etc` | Configuration files |
| `/var` | Variable data: logs (`/var/log`), spool, cache |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/usr` | Installed software and libraries |
| `/opt` | Optional/3rd party software |
| `/tmp` | Temporary files (cleared on reboot or by policy) |
| `/proc` | Virtual FS: process and kernel info |
| `/sys` | Virtual FS: devices and kernel parameters |
| `/dev` | Device files |
| `/boot` | Kernel, initramfs, GRUB files |

### Q9. What is the `/proc` filesystem?
A virtual filesystem showing live kernel/process data. Examples: `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<pid>/status`, `/proc/<pid>/fd` (open files), `/proc/sys` (tunable kernel parameters).

### Q10. What is GRUB2 and where is its config?
The bootloader. On RHEL: `/boot/grub2/grub.cfg` (generated) from `/etc/default/grub`. Regenerate with `grub2-mkconfig -o /boot/grub2/grub.cfg` (UEFI path is `/boot/efi/EFI/<distro>/grub.cfg`). Don't edit `grub.cfg` directly.

## 🔴 Hard

### Q11. The server is stuck at boot and drops to "emergency mode". What are common causes?
1. **Bad `/etc/fstab`** entry (wrong UUID, missing disk, typo, NFS not reachable).
2. **Filesystem corruption** → needs `fsck`/`xfs_repair`.
3. Missing/wrong **initramfs** after kernel update.
4. Failed mount of a non-critical disk – use `nofail` option.

Fix flow: enter root password → `journalctl -xb` → `mount -o remount,rw /` → fix `/etc/fstab` → `systemctl daemon-reload` → `reboot`.

### Q12. How do you reset a forgotten root password on RHEL?
1. At GRUB press `e`, add `rd.break` to the end of the `linux` line, `Ctrl+X`.
2. `mount -o remount,rw /sysroot` → `chroot /sysroot`
3. `passwd root`
4. `touch /.autorelabel` (important for SELinux)
5. `exit` → `exit` (reboot).

### Q13. Kernel panic – what is it and how do you investigate?
A fatal kernel error where the system halts. Investigate with **kdump** (crash dump in `/var/crash`), analyze with `crash` utility, check `dmesg`, last kernel messages, recent changes (kernel/driver update, bad hardware, RAM). Boot an older kernel from GRUB to recover.

### Q14. What happens when you type a command and press Enter?
Shell parses → checks alias/builtin/`$PATH` → `fork()` creates a child → child calls `execve()` to load the program → parent `wait()`s (or runs in background) → child exits and returns an exit code (`$?`).

---

# 2. Files, Permissions and Links

## 🟢 Easy

### Q1. Explain Linux file permissions.
```
-rwxr-xr-- 1 user group 1024 Jan 1 file.sh
 │└┬┘└┬┘└┬┘
 │ │  │  └─ others: r--  (4)
 │ │  └──── group : r-x  (5)
 │ └─────── owner : rwx  (7)
 └───────── file type (- file, d directory, l symlink)
```
`r=4, w=2, x=1`. `chmod 754 file.sh`, `chown user:group file`.

### Q2. What do r, w, x mean for a directory?
- `r`: list names inside.
- `w`: create/delete/rename files inside.
- `x`: enter (`cd`) and access files inside.

### Q3. Hard link vs Soft (symbolic) link?
| | Hard link | Soft link |
|---|---|---|
| Points to | Same **inode** | A **path** (name) |
| Original deleted | Data still available | Link breaks (dangling) |
| Across filesystems | No | Yes |
| Directories | No | Yes |
| Command | `ln file link` | `ln -s file link` |

### Q4. What is an inode?
A data structure storing file metadata (owner, permissions, size, timestamps, block locations) — **not** the filename. The filename lives in the directory entry that points to the inode number. See with `ls -i`, `stat file`.

### Q5. What is umask?
Default permission mask. Default files = 666 − umask, directories = 777 − umask. With `umask 022`: files 644, directories 755.

## 🟡 Medium

### Q6. What are SUID, SGID and Sticky bit?
| Bit | Effect | Example |
|---|---|---|
| **SUID** (4xxx) | File runs with **owner's** privileges | `/usr/bin/passwd` |
| **SGID** (2xxx) | File runs with **group's** privileges; on a directory, new files inherit the group | shared project folders |
| **Sticky** (1xxx) | In a directory, only the file owner (or root) can delete their files | `/tmp` (`drwxrwxrwt`) |

Set: `chmod u+s file`, `chmod g+s dir`, `chmod +t dir`. Find SUID files: `find / -perm -4000 -type f 2>/dev/null`.

### Q7. What are ACLs and when would you use them?
Access Control Lists give permissions to **specific users/groups** beyond the single owner/group model.
`setfacl -m u:alice:rw file`, `getfacl file`. Useful when one file must be shared with several different people.

### Q8. What are special file attributes (`chattr`)?
`chattr +i file` makes a file **immutable** (even root can't modify/delete until `chattr -i`). `+a` = append-only. View: `lsattr`.

### Q9. `find` examples every engineer should know.
```bash
find /var/log -name "*.log" -mtime +30              # older than 30 days
find / -size +500M -type f 2>/dev/null              # big files
find /app -type f -user appuser                     # files by owner
find /tmp -type f -mtime +7 -delete                 # cleanup
find . -name "*.conf" -exec grep -l "password" {} \;
```

## 🔴 Hard

### Q10. How does Linux delete a file? Why can disk space remain used after `rm`?
A file is freed only when its **link count is 0 AND no process has it open**. If a process still holds a deleted file open (common with log files), the space stays used.
Find: `lsof +L1` or `lsof | grep deleted`. Fix: restart the process, or truncate through the fd: `> /proc/<pid>/fd/<n>`.

### Q11. What is the difference between `cp`, `mv` and `rsync`? When is `mv` instant?
- `cp` copies data. `rsync` copies only differences and can resume.
- `mv` within the **same filesystem** just renames the directory entry (instant). Across filesystems it copies then deletes.

### Q12. How do you recover a deleted file?
Backups/snapshots first. If a process still has it open: copy from `/proc/<pid>/fd/<n>`. Otherwise extundelete/photorec for ext4 with low success; xfs has no easy undelete. **Stop writing to the disk immediately.**

---

# 3. Processes and Signals

## 🟢 Easy

### Q1. What is a process? Program vs process?
A **program** is a file on disk. A **process** is a running instance with its own PID, memory, open files and state.

### Q2. How do you see running processes?
`ps aux`, `ps -ef`, `top`, `htop`, `pgrep nginx`, `pstree -p`.

### Q3. Common process states?
| State | Code | Meaning |
|---|---|---|
| Running / Runnable | R | Using CPU or waiting for CPU |
| Sleeping (interruptible) | S | Waiting for event |
| **Uninterruptible sleep** | **D** | Waiting for I/O; can't be killed |
| Stopped | T | Paused (Ctrl+Z / SIGSTOP) |
| **Zombie** | **Z** | Finished but parent hasn't read exit status |

### Q4. Foreground vs background jobs?
`command &` runs in background; `jobs`, `fg %1`, `bg %1`; `Ctrl+Z` suspends; `nohup cmd &` or `disown` keeps it running after logout; or use `tmux`/`screen`.

### Q5. How do you kill a process?
```bash
kill <pid>          # SIGTERM (15) - polite, allows cleanup
kill -9 <pid>       # SIGKILL - forced, cannot be caught
pkill -f "name"     # by name/pattern
killall nginx
```
Always try `SIGTERM` first.

## 🟡 Medium

### Q6. Important signals?
| Signal | No. | Meaning |
|---|---|---|
| SIGHUP | 1 | Hangup / many daemons reload config |
| SIGINT | 2 | Ctrl+C |
| SIGQUIT | 3 | Quit + core dump (Java: **thread dump**) |
| SIGKILL | 9 | Force kill, can't be ignored |
| SIGTERM | 15 | Graceful terminate (default) |
| SIGSTOP | 19 | Pause, can't be ignored |
| SIGCONT | 18 | Resume |
| SIGSEGV | 11 | Invalid memory access |

### Q7. What is a zombie process? How do you remove it?
A child that has exited but whose parent has not called `wait()` to collect the exit code. It uses no CPU/memory, only a process table slot. You **can't kill a zombie** (it's already dead). Fix: signal/restart the **parent** (`kill -SIGCHLD <ppid>`), or kill the parent so `init/systemd` adopts and reaps it. Find: `ps aux | awk '$8=="Z"'`.

### Q8. What is an orphan process?
A running process whose parent died. It is adopted by PID 1 (systemd), which reaps it when it finishes.

### Q9. What is a daemon?
A background service process with no controlling terminal (sshd, crond, nginx). Managed by systemd today.

### Q10. Explain `fork()` and `exec()`.
- `fork()`: creates a child copy of the current process (uses **copy-on-write**, so memory isn't really copied until changed).
- `exec()`: replaces the process image with a new program.
Shell = `fork` + `exec`.

## 🔴 Hard

### Q11. A process is in "D" state and can't be killed. What now?
D = uninterruptible sleep, usually waiting for **storage/NFS** I/O or a faulty driver. `kill -9` has no effect until the I/O returns.
Check: `dmesg -T | tail`, `iostat -x 1`, `cat /proc/<pid>/stack` (root), `mount | grep nfs`. Fix the underlying cause (storage, network, NFS server). Last resort: reboot. For NFS, use `soft`/`timeo` options carefully or `umount -f/-l`.

### Q12. How do you find what a hung process is doing?
```bash
strace -p <pid> -f -tt            # system calls live
lsof -p <pid>                     # open files and sockets
cat /proc/<pid>/status            # state, memory, threads
ls -l /proc/<pid>/fd | wc -l      # number of open files
pstack <pid> / gdb -p <pid> -batch -ex "thread apply all bt"   # stack traces
```

### Q13. What is a core dump and how do you enable it?
A snapshot of process memory when it crashes (SIGSEGV, SIGABRT). Enable: `ulimit -c unlimited`; configure `/proc/sys/kernel/core_pattern` or **systemd-coredump** (`coredumpctl list`, `coredumpctl gdb`). Analyze with `gdb binary core`.

### Q14. What is the difference between `nice` and `renice`? `ionice`?
- `nice -n 10 cmd`: start with lower priority (range −20 highest to 19 lowest).
- `renice -n 5 -p <pid>`: change for a running process.
- `ionice -c3 cmd`: idle I/O priority (good for backups).

---

# 4. Threads and Thread Handling

## 🟢 Easy

### Q1. What is a thread? Process vs thread?
| | Process | Thread |
|---|---|---|
| Memory | Own address space | **Shares** memory with other threads of same process |
| Creation cost | Heavier | Lighter |
| Communication | IPC (pipes, sockets) | Shared variables (needs locking) |
| Crash impact | Isolated | Can bring down whole process |

### Q2. How does Linux treat threads internally?
Linux makes no big difference: both are **tasks**. A thread is created with `clone()` sharing memory, files and signal handlers with its parent. Each task has a **TID**; the main thread's TID equals the **PID** (TGID, thread group id).

### Q3. How do you see threads of a process?
```bash
ps -eLf | grep <pid>            # LWP column = thread id
ps -o nlwp -p <pid>             # number of threads
top -H -p <pid>                 # per-thread CPU
ls /proc/<pid>/task             # one directory per thread
```

### Q4. What are the benefits of multithreading?
Better CPU use on multi-core machines, faster context switching than processes, easy data sharing, and responsiveness (one thread waits on I/O while others work).

## 🟡 Medium

### Q5. What is a race condition? A deadlock?
- **Race condition**: result depends on timing of threads accessing shared data without proper locking.
- **Deadlock**: two or more threads wait on each other's locks forever.
  - Example: T1 holds A waits B, T2 holds B waits A.
  - Prevent: acquire locks in the **same order**, use timeouts/try-lock, hold locks for a short time.

### Q6. Mutex vs Semaphore vs Spinlock?
| Primitive | Description |
|---|---|
| **Mutex** | Only one thread inside the critical section; owner unlocks |
| **Semaphore** | Counter allowing N threads (e.g., connection pool of 10) |
| **Spinlock** | Thread busy-waits (loops) instead of sleeping; for very short critical sections |

### Q7. What is context switching and why does it cost?
CPU saves the state (registers, program counter) of one thread and loads another's. Costs CPU cycles and cache misses. Too many threads → too many context switches → slow system. Check: `vmstat 1` (column `cs`), `pidstat -w 1`.

### Q8. What is a thread pool?
A fixed set of reusable worker threads that take tasks from a queue. Avoids the cost of creating threads per request and limits resource use (Tomcat/WildFly/Nginx worker models).

### Q9. How do you check the maximum number of threads/processes?
```bash
ulimit -u                                   # per-user process/thread limit
cat /proc/sys/kernel/threads-max            # system wide
cat /proc/sys/kernel/pid_max
cat /proc/sys/vm/max_map_count              # memory mappings (thread stacks count)
systemctl show <svc> -p TasksMax            # systemd per-service limit
```

## 🔴 Hard

### Q10. "Cannot create native thread" / "fork: retry: Resource temporarily unavailable". Cause and fix?
You hit a limit:
1. `ulimit -u` (nproc) for the user → raise in `/etc/security/limits.d/` .
2. systemd `TasksMax` / `DefaultTasksMax` → set `TasksMax=infinity` or higher in the unit.
3. `kernel.pid_max`, `kernel.threads-max`, `vm.max_map_count`.
4. cgroup pids limit in containers (`pids.max`).
5. Out of memory (each thread has a stack, default ~8 MB virtual in C, ~1 MB in Java).
Also find the **thread leak** causing it: `ps -o nlwp -p <pid>` over time.

### Q11. How do you take and read a Java thread dump (WildFly/Tomcat) for a hung app?
```bash
jstack -l <pid> > td1.txt           # or: kill -3 <pid>  (dump goes to app stdout log)
```
Take **3 dumps, 5–10 seconds apart**. Look for:
- Many threads `BLOCKED` on the same lock → lock contention/deadlock (jstack prints "Found one Java-level deadlock").
- Many threads `WAITING` on a DB/connection pool → pool exhausted.
- A few threads `RUNNABLE` in the same method repeatedly → CPU hotspot.

### Q12. Find which thread is burning 100% CPU in a Java process.
```bash
top -H -p <pid>                     # note the hot thread id (decimal)
printf '%x\n' <tid>                 # convert to hex
jstack <pid> | grep -A 20 "nid=0x<hex>"    # find that thread's stack
```

### Q13. High CPU in system (`sy`) mode with many threads. What could it be?
Excess context switching, lock contention (futex), too many threads, heavy syscalls, or network interrupt load. Tools: `pidstat -wt 1`, `perf top`, `strace -c -f -p <pid>` (system call summary), `vmstat 1`.

### Q14. What is thread-safe code and how is it achieved?
Code that behaves correctly when accessed by multiple threads. Achieved by: immutability, thread-local storage, locks/mutexes, atomic operations, lock-free data structures, message passing instead of shared state.

---

# 5. CPU, Load Average and Scheduling

## 🟢 Easy

### Q1. What is load average?
Average number of tasks that are **running, waiting for CPU, or in uninterruptible I/O sleep (D)** over 1, 5 and 15 minutes. Seen in `uptime`/`top`.
Rule of thumb: load ≈ number of cores = fully used. Load > cores = queueing.

### Q2. How do you check CPU count and usage?
`nproc`, `lscpu`, `top` (press `1` for per-core), `mpstat -P ALL 1`, `sar -u 1`.

### Q3. What do the CPU fields in `top` mean?
| Field | Meaning |
|---|---|
| us | User space |
| sy | Kernel/system |
| ni | Niced processes |
| id | Idle |
| **wa** | Waiting for I/O |
| hi/si | Hardware/software interrupts |
| st | Stolen by hypervisor (VM) |

## 🟡 Medium

### Q4. Load average is high but CPU usage is low. Why?
Tasks are blocked on **I/O (D state)** — slow disk, NFS hang, database waits. Check `top` `wa`, `iostat -xz 1`, `ps -eo state,pid,cmd | grep '^D'`, `vmstat 1` (column `b` = blocked).

### Q5. CPU is high with high `st` (steal). What does this mean?
The VM is waiting for the physical CPU because the hypervisor/host is overloaded (noisy neighbor). Fix: resize/move VM, reduce host overcommit; nothing inside the guest will fix it.

### Q6. How does the Linux scheduler work?
**CFS (Completely Fair Scheduler)** gives each runnable task a fair share of CPU time based on weight (nice value). Newer kernels use **EEVDF**. Real-time policies (`SCHED_FIFO`, `SCHED_RR`) get priority over normal ones. Check with `chrt -p <pid>`.

### Q7. How do you bind a process to specific CPUs?
`taskset -c 0,1 command` or `taskset -cp 0,1 <pid>`. In systemd: `CPUAffinity=`. Used for performance tuning/NUMA.

## 🔴 Hard

### Q8. A server is slow. Give a systematic approach (USE method).
For each resource check **Utilization, Saturation, Errors**:
```bash
uptime                      # load trend
vmstat 1 5                  # r (run queue), b (blocked), si/so (swap), wa, cs
mpstat -P ALL 1             # per-core
iostat -xz 1                # disk: %util, await, aqu-sz
free -h                     # memory, swap
sar -n DEV 1                # network throughput
ss -s ; ss -tan state established | wc -l
dmesg -T | tail -50         # errors, OOM, I/O errors
top / pidstat 1             # which process
```
Find the bottleneck (CPU, memory, disk, network) → find the process → investigate logs/stack.

### Q9. What are interrupts and softirqs? Why might one CPU be at 100%?
Network cards raise interrupts handled by one CPU if not balanced. Check `/proc/interrupts`, `mpstat -I`. Fix: enable **irqbalance**, **RSS/RPS** (multiqueue NICs), tune IRQ affinity.

### Q10. What is `perf` and how do you use it?
Linux profiler. `perf top` shows hot functions live; `perf record -g -p <pid> -- sleep 30` + `perf report` shows call stacks; used to find CPU hotspots (and generate flame graphs).

---

# 6. Memory Management

## 🟢 Easy

### Q1. How do you check memory?
`free -h`, `cat /proc/meminfo`, `vmstat`, `top` (press `M` to sort by memory), `ps aux --sort=-%mem | head`.

### Q2. What do the columns of `free -h` mean?
- **total**: installed RAM
- **used**: used by processes (not including reclaimable cache)
- **free**: completely unused
- **buff/cache**: file cache (reclaimable)
- **available**: **memory that can be given to apps without swapping** ← the number to watch

Linux uses free RAM for cache on purpose. "Low free" is **not** a problem; low **available** is.

### Q3. What is swap?
Disk space used as extra memory when RAM is full. Slower than RAM. Check `swapon --show`, create with `mkswap` + `swapon`.

### Q4. What is virtual memory?
Each process sees its own large address space; the kernel maps it to physical RAM (or swap) using page tables. Gives isolation and allows more address space than RAM.

## 🟡 Medium

### Q5. VSZ vs RSS?
- **VSZ**: virtual memory reserved (includes unused/shared mappings).
- **RSS**: actual physical memory used now.
Look at **RSS** (and PSS for shared memory accuracy via `smem`).

### Q6. What is the page cache and buffer?
Cache of file data in RAM to speed up reads/writes. Dirty pages are flushed to disk later. `sync` flushes now. Clearing cache (`echo 3 > /proc/sys/vm/drop_caches`) is for testing only, not a fix.

### Q7. What is swappiness?
`vm.swappiness` (0–100, default 60) controls how eager the kernel is to swap vs drop cache. DB servers often use lower (e.g., 1–10). Set with `sysctl -w vm.swappiness=10` and persist in `/etc/sysctl.d/`.

### Q8. What is the OOM Killer?
When memory is exhausted and can't be reclaimed, the kernel kills a process with the highest **oom_score** to save the system.
Check: `dmesg -T | grep -i "killed process"`, `journalctl -k | grep -i oom`.
Protect a critical process: `echo -1000 > /proc/<pid>/oom_score_adj` (or `OOMScoreAdjust=-1000` in systemd).

### Q9. What are Huge Pages / Transparent Huge Pages (THP)?
Larger memory pages (2 MB/1 GB) reduce page-table overhead. Databases (Oracle, MongoDB, Redis) often recommend **disabling THP** (latency spikes) and using explicit HugePages for Oracle.

## 🔴 Hard

### Q10. Process memory keeps growing (memory leak). How do you investigate?
1. Confirm trend: `ps -o pid,rss,cmd -p <pid>` in a loop / monitoring graph.
2. `pmap -x <pid>`, `/proc/<pid>/smaps` – which region grows (heap, mmap, stack)?
3. Native apps: `valgrind`, `heaptrack`, `jemalloc` profiling. Java: heap dump (`jmap -dump`) + analysis with MAT; check `-Xmx` vs container limit.
4. Check **thread count** (stacks) and file cache confusion.
5. Short-term: restart/schedule restarts, set limits (cgroup `MemoryMax=`). Long-term: fix code.

### Q11. System has free RAM but is swapping, or "available" is low with plenty of cache. Explain.
Swap can hold **idle anonymous pages** even with free RAM (swappiness). If `si/so` in `vmstat` are continuously non-zero, it's real pressure. Look at **slab** (`slabtop`), **shmem/tmpfs** usage (`df -h /dev/shm`), and unreclaimable memory (`/proc/meminfo`: `Slab`, `SUnreclaim`, `Shmem`).

### Q12. Container was OOM-killed but the host has lots of memory. Why?
The container's **cgroup memory limit** was hit (`memory.max`). Check `dmesg` ("Memory cgroup out of memory"), `kubectl describe pod` (`OOMKilled`), and raise limit or fix usage. Page cache counts toward the cgroup limit too.

### Q13. What is NUMA?
On multi-socket servers each CPU has "local" memory. Access to remote memory is slower. Tools: `numactl --hardware`, `numastat`, `numactl --cpunodebind=0 --membind=0 cmd`. Wrong placement causes latency in DB/large-memory apps.

---

# 7. Disk, Filesystem and LVM

## 🟢 Easy

### Q1. Commands to check disk usage?
```bash
df -hT                  # filesystem usage and type
df -i                   # inode usage
du -sh /var/*           # directory sizes
du -h --max-depth=1 / 2>/dev/null | sort -rh | head
lsblk -f                # block devices, FS, UUID, mounts
blkid                   # UUIDs
```

### Q2. What is /etc/fstab?
Config for filesystems mounted at boot. Fields: `device  mountpoint  fstype  options  dump  fsck-order`.
```
UUID=abcd-1234  /app  xfs  defaults,nofail  0 0
```
Always use **UUID**, test with `mount -a` before reboot.

### Q3. What is LVM and why use it?
Logical Volume Manager gives flexible storage: resize volumes online, span multiple disks, take snapshots.
```
Disk/Partition → PV (Physical Volume) → VG (Volume Group) → LV (Logical Volume) → Filesystem
```

### Q4. Common filesystems?
**ext4** (stable, can grow and shrink), **xfs** (RHEL default, high performance, can **grow only**), **btrfs**, **NFS** (network), **tmpfs** (RAM).

## 🟡 Medium

### Q5. How do you extend an LVM volume and filesystem online?
```bash
# New disk /dev/sdc
pvcreate /dev/sdc
vgextend vg_data /dev/sdc
lvextend -l +100%FREE -r /dev/vg_data/lv_app     # -r resizes filesystem too
# Or manually:
xfs_growfs /app          # xfs (use mount point)
resize2fs /dev/vg_data/lv_app   # ext4
```
If only the cloud disk was enlarged: `growpart /dev/sdb 1` → `pvresize /dev/sdb1` → `lvextend -r ...`.

### Q6. How do you add a new disk and mount it permanently?
```bash
lsblk
parted /dev/sdc mklabel gpt && parted /dev/sdc mkpart primary 0% 100%
mkfs.xfs /dev/sdc1
mkdir /data && mount /dev/sdc1 /data
blkid /dev/sdc1                       # copy UUID
echo 'UUID=<uuid> /data xfs defaults,nofail 0 0' >> /etc/fstab
mount -a                              # test
```

### Q7. `df` shows 100% but `du` shows less. Why?
- Deleted files still held open by a process (`lsof +L1`).
- Files hidden **under a mount point** (data written before the disk was mounted).
- Reserved blocks (ext4 reserves 5% for root).
- Snapshots/LVM thin-pool usage.

### Q8. "No space left on device" but `df -h` shows free space. Why?
**Inodes exhausted** (millions of tiny files). Check `df -i`; find the folder: `for d in /*; do echo $d $(find $d -xdev | wc -l); done`. Delete the small files (sessions, mail queue, cache).

### Q9. What does RAID do? Common levels?
| Level | Description | Fault tolerance |
|---|---|---|
| RAID 0 | Striping, speed | None |
| RAID 1 | Mirroring | 1 disk |
| RAID 5 | Striping + parity (min 3) | 1 disk |
| RAID 6 | Double parity (min 4) | 2 disks |
| RAID 10 | Mirror + stripe (min 4) | 1 per mirror pair |
Software RAID: `mdadm`, check `cat /proc/mdstat`.

## 🔴 Hard

### Q10. Disk I/O is slow. How do you diagnose?
```bash
iostat -xz 1           # %util (~100% = saturated), await (latency ms), aqu-sz (queue), r/s w/s
iotop -oPa             # which process does I/O
pidstat -d 1           # per-process I/O
dmesg -T | grep -i -E "error|i/o|sd[a-z]"   # disk errors
smartctl -a /dev/sda   # disk health (physical)
```
Think: noisy backup job, small random I/O, wrong scheduler, cloud disk IOPS/throughput limit (cap by disk or VM size), filesystem full/fragmented.

### Q11. Filesystem became read-only. Why and what to do?
Kernel remounts read-only on **errors** (disk problem, corruption, storage path failure; ext4 `errors=remount-ro`).
Check `dmesg`, `journalctl -k`. Then: stop apps → unmount → `fsck -y /dev/...` (ext4) or `xfs_repair /dev/...` (xfs) → remount. Check underlying hardware/cloud disk health.

### Q12. xfs vs ext4 – how to choose? Can you shrink xfs?
xfs: better for large files, parallel I/O, default in RHEL. **xfs cannot be shrunk** (backup, recreate, restore). ext4 can shrink (offline). Choose xfs for big data/DB, ext4 when shrink flexibility is needed.

### Q13. What is an LVM snapshot and when is it used?
Point-in-time copy using copy-on-write. Used for consistent backups or testing patches: `lvcreate -s -n snap1 -L 5G /dev/vg/lv`. If snapshot space fills, snapshot becomes invalid. Merge/rollback with `lvconvert --merge`.

### Q14. NFS mount is hanging the system. What do you do?
`hard` mounts retry forever and processes go to **D state**. Check network/NFS server, `showmount -e`, `nfsstat`. Use `mount -o soft,timeo=100,retrans=3` carefully (risk of data corruption on writes), `umount -f` / `umount -l`. Add `_netdev,nofail` in fstab.

---

# 8. Networking

## 🟢 Easy

### Q1. Commands to view network configuration?
```bash
ip addr show             # IPs (replaces ifconfig)
ip route                 # routing table (replaces route/netstat -r)
ip link                  # interfaces and state
ss -tulnp                # listening ports with process (replaces netstat)
nmcli device status      # NetworkManager
cat /etc/resolv.conf     # DNS servers
hostnamectl
```

### Q2. How do you check if a port is open/listening?
- Locally: `ss -tulnp | grep :8080`
- Remote: `nc -zv host 8080`, `telnet host 8080`, `curl -v telnet://host:8080`.

### Q3. How do you test connectivity?
`ping host` (ICMP), `traceroute host` / `mtr host` (path and latency), `curl -v https://site`, `nslookup` / `dig` (DNS).

### Q4. TCP vs UDP?
| | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake) | Connectionless |
| Reliability | Ordered, retransmits | Best effort |
| Use | HTTP, SSH, DB | DNS, streaming, VoIP |

## 🟡 Medium

### Q5. Explain TCP 3-way handshake and connection close.
`SYN → SYN-ACK → ACK` to open. Close: `FIN → ACK → FIN → ACK`.

### Q6. Important TCP states you see in `ss`?
| State | Meaning |
|---|---|
| LISTEN | Waiting for connections |
| ESTABLISHED | Active connection |
| **TIME_WAIT** | Normal after closing; waits (60s) to catch delayed packets |
| **CLOSE_WAIT** | Remote closed but **local app hasn't closed** the socket → usually an application bug (leak) |
| SYN_RECV / SYN_SENT | Handshake in progress (many = SYN flood or firewall drop) |

Count by state: `ss -tan | awk 'NR>1{print $1}' | sort | uniq -c`.

### Q7. How does DNS resolution work on Linux?
Order set in `/etc/nsswitch.conf` (`hosts: files dns`): first `/etc/hosts`, then DNS servers from `/etc/resolv.conf` (often managed by NetworkManager / systemd-resolved). Test: `dig +short example.com`, `dig @8.8.8.8 example.com`, `resolvectl status`.

### Q8. How to configure a static IP on RHEL?
```bash
nmcli con mod eth0 ipv4.addresses 10.0.1.10/24 ipv4.gateway 10.0.1.1 \
  ipv4.dns 10.0.0.2 ipv4.method manual
nmcli con up eth0
```
(Ubuntu uses **netplan**: `/etc/netplan/*.yaml` + `netplan apply`.)

### Q9. What is NAT, and what is IP forwarding?
NAT rewrites source/destination IPs (private → public). For Linux acting as a router: `sysctl -w net.ipv4.ip_forward=1` + firewall masquerade rule.

## 🔴 Hard

### Q10. A service is not reachable from another server. Troubleshooting steps?
1. **App listening?** `ss -tulnp | grep <port>` – bound to `0.0.0.0` or `127.0.0.1` only?
2. **Local test**: `curl localhost:<port>`.
3. **Host firewall**: `firewall-cmd --list-all` / `iptables -L -n` / `nft list ruleset`.
4. **SELinux**: `ausearch -m avc -ts recent` (port label).
5. **Network path**: from client `nc -zv`, `traceroute`, check cloud **NSG / security group**, route tables.
6. **Packet capture** on server: `tcpdump -i any port 8080 -nn` – do SYN packets arrive? Is SYN-ACK sent?
7. DNS correct? Right IP?

Interpretation: no SYN arrives → network/firewall upstream; SYN arrives but no reply → host firewall/app; reply sent but client doesn't get it → return route/asymmetric path.

### Q11. How to use `tcpdump` effectively?
```bash
tcpdump -i eth0 -nn host 10.0.0.5 and port 443
tcpdump -i any -nn -c 100 port 53                # DNS
tcpdump -i eth0 -w capture.pcap                  # save, open in Wireshark
tcpdump -i eth0 'tcp[tcpflags] & (tcp-syn) != 0' # only SYN packets
```

### Q12. Too many CLOSE_WAIT or TIME_WAIT connections – what to do?
- **CLOSE_WAIT** → fix the application (close sockets/connections properly, connection pooling, check thread dumps).
- **TIME_WAIT** → usually normal; use keep-alive/connection reuse; tune `net.ipv4.ip_local_port_range`, `tcp_tw_reuse`; avoid `tcp_tw_recycle` (removed).

### Q13. "Connection refused" vs "Connection timed out"?
- **Refused**: host reachable but nothing listening on that port (or RST sent by firewall).
- **Timed out**: packets dropped silently (firewall/NSG/routing) or host down.

### Q14. Useful `sysctl` network tunings?
```bash
net.core.somaxconn = 4096                 # listen backlog
net.ipv4.tcp_max_syn_backlog = 4096
net.ipv4.ip_local_port_range = 10240 65535
net.ipv4.tcp_keepalive_time = 300
fs.file-max = 2097152
```
Apply: `sysctl --system`; persist in `/etc/sysctl.d/99-custom.conf`.

### Q15. What is bonding / teaming? What are bridges?
- **Bonding**: combine NICs for redundancy/throughput (modes like active-backup, LACP 802.3ad).
- **Bridge**: virtual switch connecting VMs/containers to the physical network (KVM, Docker).

---

# 9. systemd and Services

## 🟢 Easy

### Q1. Basic service commands?
```bash
systemctl status nginx
systemctl start|stop|restart|reload nginx
systemctl enable nginx        # start at boot
systemctl enable --now nginx  # enable and start
systemctl disable nginx
systemctl is-active nginx ; systemctl is-enabled nginx
systemctl list-units --type=service --state=failed
```

### Q2. restart vs reload?
`restart` stops and starts (brief downtime). `reload` asks the process to re-read config without stopping (if supported).

### Q3. How do you view service logs?
`journalctl -u nginx`, `journalctl -u nginx -f` (follow), `journalctl -u nginx --since "1 hour ago"`, `journalctl -xe`.

## 🟡 Medium

### Q4. Write a simple systemd unit file.
`/etc/systemd/system/myapp.service`:
```ini
[Unit]
Description=My Application
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/app
ExecStart=/app/bin/start.sh
Restart=on-failure
RestartSec=5
LimitNOFILE=65535
Environment=ENV=prod

[Install]
WantedBy=multi-user.target
```
Then: `systemctl daemon-reload && systemctl enable --now myapp`.

### Q5. What are the Type= options?
| Type | Use |
|---|---|
| simple | Main process stays in foreground (default) |
| forking | Process forks into background, needs PIDFile |
| oneshot | Runs once and exits (scripts) |
| notify | Process tells systemd when ready |

### Q6. `After=` vs `Requires=` vs `Wants=`?
- `After=`: ordering only (start after X).
- `Wants=`: soft dependency (start X too, but continue if it fails).
- `Requires=`: hard dependency (if X fails, this unit fails).

### Q7. How do you override a unit without editing the vendor file?
`systemctl edit myapp` → creates `/etc/systemd/system/myapp.service.d/override.conf`. Run `systemctl daemon-reload` after manual changes.

### Q8. systemd timer vs cron?
Timers give logging in journal, dependency handling, `Persistent=true` (run missed jobs), randomized delay and resource controls. Cron is simpler. Check timers: `systemctl list-timers`.

## 🔴 Hard

### Q9. A service keeps failing to start. How do you debug?
```bash
systemctl status myapp -l
journalctl -u myapp -b --no-pager | tail -100
systemd-analyze verify /etc/systemd/system/myapp.service   # syntax
sudo -u appuser /app/bin/start.sh                           # run manually as same user
ausearch -m avc -ts recent                                  # SELinux denials
```
Common causes: wrong user/permissions, missing env var, port already used (`ss -tulnp`), wrong `Type=`, path typo, SELinux, resource limits.

### Q10. How do you analyze slow boot?
`systemd-analyze` (total time), `systemd-analyze blame` (slowest units), `systemd-analyze critical-chain` (dependency chain causing delay).

### Q11. "Too many open files" for a service even after editing limits.conf. Why?
`/etc/security/limits.conf` applies to **PAM login sessions**, not systemd services. Use `LimitNOFILE=` in the unit (or `DefaultLimitNOFILE` in `/etc/systemd/system.conf`). Verify: `cat /proc/<pid>/limits`, `systemctl show myapp -p LimitNOFILE`, count open files `ls /proc/<pid>/fd | wc -l`.

### Q12. How do you resource-limit a service with systemd?
```ini
[Service]
MemoryMax=2G
CPUQuota=150%
TasksMax=512
IOWeight=100
```
This uses cgroups under the hood.

---

# 10. Logs and Monitoring Tools

## 🟢 Easy

### Q1. Where are the important logs?
| Log | Content |
|---|---|
| `/var/log/messages` (RHEL) / `/var/log/syslog` (Debian) | General system log |
| `/var/log/secure` / `/var/log/auth.log` | Authentication, sudo, ssh |
| `/var/log/dmesg` or `dmesg` | Kernel ring buffer |
| `/var/log/audit/audit.log` | SELinux/audit events |
| `/var/log/cron` | Cron jobs |
| `/var/log/yum.log` / `dnf.log` | Package operations |
| `journalctl` | systemd journal |

### Q2. How to search and watch logs?
```bash
tail -f /var/log/messages
grep -i error /var/log/messages | tail
journalctl -p err -b            # errors since boot
journalctl -k                   # kernel messages
dmesg -T | tail                 # human-readable timestamps
```

### Q3. What is logrotate?
Rotates, compresses and removes old logs to prevent disk filling. Config: `/etc/logrotate.conf`, `/etc/logrotate.d/`. Test: `logrotate -d /etc/logrotate.d/myapp` (debug) or `-f` (force).

## 🟡 Medium

### Q4. Essential performance tools and what each shows.
| Tool | Purpose |
|---|---|
| `top` / `htop` | Live process view |
| `vmstat 1` | CPU, memory, swap, run queue, I/O |
| `iostat -xz 1` | Disk performance |
| `mpstat -P ALL 1` | Per-CPU |
| `pidstat 1` | Per-process CPU/IO/context switches |
| `sar` | Historical metrics (sysstat package) |
| `free -h`, `slabtop` | Memory |
| `ss`, `iftop`, `nload` | Network |
| `lsof` | Open files/sockets |
| `strace` | System calls |
| `perf` | CPU profiling |

### Q5. Persistent journal – how do you enable it?
By default journal may be in memory (`/run/log/journal`). Create `/var/log/journal`, set `Storage=persistent` in `/etc/systemd/journald.conf`, `systemctl restart systemd-journald`. Limit size with `SystemMaxUse=`.

### Q6. What is `sar` and why is it useful?
Collects metrics every 10 min (sysstat). Lets you look **back in time** at an incident: `sar -u -f /var/log/sa/sa<day>`, `sar -r` (memory), `sar -q` (load), `sar -n DEV` (network).

## 🔴 Hard

### Q7. How do you set up monitoring and alerting for Linux servers?
Typical stack: **node_exporter → Prometheus → Alertmanager → Grafana**, plus log shipping (Promtail/Fluent Bit/Filebeat → Loki/ELK). Alert on: CPU/memory saturation, disk >85% and inode usage, load per core, swap in/out, failed systemd units, service down, certificate expiry, OOM kills, clock drift.

### Q8. What is `auditd` used for?
Kernel-level auditing: who changed a file, who ran a command, failed logins. Rules: `auditctl -w /etc/passwd -p wa -k passwd_change`; search `ausearch -k passwd_change`; reports `aureport`. Required for many compliance standards.

---

# 11. Users, sudo and SSH

## 🟢 Easy

### Q1. How do you manage users and groups?
```bash
useradd -m -s /bin/bash alice       # create
passwd alice
usermod -aG wheel alice             # add to group (-a is important!)
userdel -r alice                    # delete with home
id alice ; groups alice
chage -l alice                      # password aging
```

### Q2. Important user files?
- `/etc/passwd`: user, UID, GID, home, shell (no password).
- `/etc/shadow`: password hashes and aging (root-only).
- `/etc/group`: groups.
- `/etc/sudoers`: sudo rules (edit only with `visudo`).

### Q3. What is sudo?
Lets permitted users run commands as root (or another user) with logging. Example sudoers line: `alice ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx`. Prefer files in `/etc/sudoers.d/`.

### Q4. `su` vs `sudo`?
`su` switches user (needs target user's password). `sudo` runs a command with your own password and is **audited and restrictable**.

## 🟡 Medium

### Q5. How does SSH key authentication work?
1. Client has a private key (`~/.ssh/id_ed25519`); server has the matching public key in `~/.ssh/authorized_keys`.
2. Server sends a challenge; client signs it with the private key; server verifies with the public key. No password crosses the network.
```bash
ssh-keygen -t ed25519
ssh-copy-id user@server
```
Permissions must be strict: `~/.ssh` = 700, `authorized_keys` = 600, home not writable by others.

### Q6. SSH hardening best practices (`/etc/ssh/sshd_config`)?
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers alice bob       # or AllowGroups
MaxAuthTries 3
ClientAliveInterval 300
Port 22 (optional change)
```
`sshd -t` to test config, then `systemctl reload sshd`. Add fail2ban / MFA / bastion host.

### Q7. SSH tunneling (port forwarding)?
```bash
ssh -L 8080:db.internal:5432 user@bastion    # local: localhost:8080 → db via bastion
ssh -R 9000:localhost:3000 user@server       # remote forward
ssh -D 1080 user@server                      # SOCKS proxy
ssh -J bastion user@private-host             # jump host
```

## 🔴 Hard

### Q8. SSH login fails. How do you troubleshoot?
Client: `ssh -vvv user@host` (shows auth methods tried). Server: `journalctl -u sshd` / `/var/log/secure`.
Check:
1. Network/port 22 reachable (`nc -zv`).
2. Wrong key / permissions on `~/.ssh` or home directory.
3. `sshd_config`: `AllowUsers`, `PasswordAuthentication`, `PubkeyAcceptedAlgorithms`.
4. **SELinux context** on `~/.ssh`: `restorecon -Rv ~/.ssh`.
5. Account locked/expired (`chage -l`, `passwd -S`), shell is `nologin`.
6. `MaxStartups` / too many connections, DNS reverse lookup delay (`UseDNS no`).

### Q9. Account locking and failed logins?
`faillock --user alice` (PAM faillock) shows/clears lockouts; `faillock --user alice --reset`. `lastlog`, `last`, `lastb`.

### Q10. What is PAM?
Pluggable Authentication Modules – framework controlling authentication for login, ssh, sudo (`/etc/pam.d/`). Used for password policy (`pam_pwquality`), lockout (`pam_faillock`), limits (`pam_limits`), MFA.

---

# 12. Security: SELinux and Firewall

## 🟢 Easy

### Q1. What is SELinux?
Mandatory Access Control: even root-run processes are limited by policy about what files/ports they can access. Modes: **Enforcing** (blocks and logs), **Permissive** (logs only), **Disabled**.
`getenforce`, `setenforce 0` (temporary), config `/etc/selinux/config`.

### Q2. What is firewalld?
Default firewall manager on RHEL (front-end for nftables). Uses **zones**.
```bash
firewall-cmd --state
firewall-cmd --list-all
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
```
Forgetting `--permanent` (or `--reload`) is a classic mistake.

## 🟡 Medium

### Q3. An app works with SELinux permissive but fails in enforcing. How do you fix it properly?
```bash
ausearch -m avc -ts recent             # find denials
sealert -a /var/log/audit/audit.log    # human-readable help
ls -Z /app/data                        # check labels
semanage fcontext -a -t httpd_sys_content_t "/app/data(/.*)?"
restorecon -Rv /app/data               # apply labels
setsebool -P httpd_can_network_connect on   # booleans
semanage port -a -t http_port_t -p tcp 8081 # allow non-standard port
```
Never leave it disabled as the "fix". Use `audit2allow` only as a last resort to build a custom module.

### Q4. Why does a file moved with `mv` cause SELinux problems but `cp` doesn't?
`mv` keeps the **old SELinux label**; `cp` creates a new file that inherits the destination directory's label. Fix with `restorecon`.

### Q5. iptables vs nftables vs firewalld?
`iptables` = old tool; `nftables` = modern kernel packet filter; `firewalld` = management layer (uses nftables). Don't mix managers.

## 🔴 Hard

### Q6. How do you harden a Linux server (checklist)?
1. Patch regularly, minimal packages, disable unused services.
2. SSH: keys only, no root login, limited users.
3. Firewall default-deny; open only needed ports.
4. SELinux enforcing; least-privilege sudo.
5. Strong password policy, MFA, account lockout.
6. File integrity (AIDE), auditd, centralized logging.
7. Separate partitions (`/tmp`, `/var`) with `noexec,nosuid,nodev` where possible.
8. Kernel hardening via sysctl, CIS benchmark scans (OpenSCAP).
9. Disk encryption (LUKS) where required, backups tested.

### Q7. How do you find which process is using a port, and who connected recently?
`ss -tulnp | grep :443`, `lsof -i :443`, `fuser 443/tcp`, `last`, `journalctl -u sshd | grep Accepted`, `ss -tnp state established`.

---

# 13. Package Management and Patching

## 🟢 Easy

### Q1. Package manager commands?
| Task | RHEL/Rocky (dnf) | Ubuntu/Debian (apt) |
|---|---|---|
| Update metadata | `dnf check-update` | `apt update` |
| Upgrade all | `dnf upgrade` | `apt upgrade` |
| Install | `dnf install pkg` | `apt install pkg` |
| Remove | `dnf remove pkg` | `apt remove pkg` |
| Search | `dnf search pkg` | `apt search pkg` |
| Which package owns file | `rpm -qf /path` | `dpkg -S /path` |
| List files of package | `rpm -ql pkg` | `dpkg -L pkg` |
| Info/installed list | `rpm -qa`, `dnf info` | `dpkg -l` |

### Q2. rpm vs dnf/yum?
`rpm` installs a single package file with no dependency resolution. `dnf/yum` resolves dependencies and uses repositories.

## 🟡 Medium

### Q3. How do you configure a repository?
`/etc/yum.repos.d/custom.repo`:
```ini
[custom]
name=Custom Repo
baseurl=https://repo.example.com/rhel9/
enabled=1
gpgcheck=1
gpgkey=https://repo.example.com/RPM-GPG-KEY
```
`dnf clean all && dnf repolist`.

### Q4. How do you patch safely?
Test in non-prod → snapshot/backup → `dnf updateinfo list security` → `dnf upgrade --security` → reboot if kernel/glibc updated (`needs-restarting -r`) → verify services → roll back with `dnf history undo <id>` if needed. Patch in rolling batches behind a load balancer.

### Q5. How do you exclude/pin a package version?
`dnf install --exclude=...`, `dnf versionlock add pkg` (python3-dnf-plugin-versionlock), or `exclude=` in `/etc/dnf/dnf.conf`.

## 🔴 Hard

### Q6. Package install fails with dependency conflict or GPG error. What do you do?
`dnf repolist`, `dnf clean all`, check enabled repos/modules (`dnf module list`), `dnf install --allowerasing` (carefully), verify gpgkey `rpm --import`, check `rpm -Va` / `rpm --rebuilddb`, ensure disk space in `/var`.

### Q7. How do you build a local mirror for air-gapped servers?
`reposync` to download, `createrepo_c` to build metadata, serve via HTTP/NFS, point `baseurl` to it; or use Red Hat Satellite / Pulp / Foreman for lifecycle management.

---

# 14. Shell Scripting and Text Processing

## 🟢 Easy

### Q1. Basic script structure.
```bash
#!/bin/bash
set -euo pipefail          # exit on error, undefined vars, pipe failures
name="${1:-world}"
echo "Hello, $name"
```
Run: `chmod +x script.sh && ./script.sh`.

### Q2. What are `$?`, `$#`, `$@`, `$$`, `$0`?
`$?` last exit code, `$#` number of args, `$@` all args, `$$` current PID, `$0` script name, `$1..$9` arguments.

### Q3. Redirection and pipes?
```bash
cmd > out.txt          # stdout overwrite
cmd >> out.txt         # append
cmd 2> err.txt         # stderr
cmd > all.txt 2>&1     # both
cmd1 | cmd2            # pipe
cmd < input.txt
```
File descriptors: 0 = stdin, 1 = stdout, 2 = stderr.

### Q4. Quotes: single vs double?
Single `'...'` = literal. Double `"..."` = variables/commands expanded. **Always quote variables** (`"$var"`) to avoid word splitting.

## 🟡 Medium

### Q5. Loops and conditions.
```bash
for host in web1 web2 web3; do
  if ping -c1 -W1 "$host" &>/dev/null; then echo "$host UP"; else echo "$host DOWN"; fi
done

while read -r line; do echo "$line"; done < file.txt

[[ -f /etc/passwd ]] && echo exists
[[ $count -gt 10 ]] && echo big
```
Tests: `-f` file, `-d` dir, `-z` empty string, `-n` non-empty, `-eq -ne -gt -lt` numbers.

### Q6. grep, awk, sed one-liners every SRE uses.
```bash
grep -rniE "error|fail" /var/log/app/ | tail
grep -v "^#" file | grep -v "^$"                      # remove comments/blank
awk '{print $1, $9}' access.log                       # selected columns
awk '{sum+=$3} END {print sum}' data.txt              # sum a column
awk '$9==500' access.log | wc -l                      # count 500s
cut -d: -f1 /etc/passwd
sed -i 's/old/new/g' file                             # replace in place
sed -n '10,20p' file                                  # lines 10-20
sort | uniq -c | sort -rn | head                      # top counts
```
Top IPs in an access log: `awk '{print $1}' access.log | sort | uniq -c | sort -rn | head`.

### Q7. How do you schedule jobs with cron?
```
# min hour day month weekday command
30 2 * * 1-5 /scripts/backup.sh >> /var/log/backup.log 2>&1
```
`crontab -e`, `crontab -l`. Use full paths (cron has minimal `$PATH`). System cron: `/etc/cron.d/`. Check `/var/log/cron`.

### Q8. Functions and error handling.
```bash
log() { echo "$(date '+%F %T') $*"; }
cleanup() { rm -f "$tmp"; }
trap cleanup EXIT
tmp=$(mktemp)
command || { log "failed"; exit 1; }
```

## 🔴 Hard

### Q9. Script works manually but fails in cron. Why?
Different environment: minimal `PATH`, no profile loaded, different working directory, no TTY, relative paths, missing env vars, `%` needs escaping in crontab, different user. Fix: absolute paths, set `PATH=` at top of crontab/script, log output, `source ~/.bash_profile` if needed.

### Q10. How do you avoid overlapping runs of a script?
```bash
exec 9>/var/lock/myjob.lock
flock -n 9 || { echo "already running"; exit 1; }
```
or use `flock -n /var/lock/job.lock command` in cron.

### Q11. Run tasks in parallel safely?
`xargs -P 4 -I{} cmd {}`, GNU `parallel`, or background jobs with `wait`:
```bash
for h in $(cat hosts.txt); do ssh "$h" uptime & done; wait
```

### Q12. Write a script: alert if any filesystem is above 85%.
```bash
#!/bin/bash
df -hP | awk 'NR>1 {gsub("%","",$5); if ($5+0 > 85) print $6" is "$5"% full"}' | \
while read -r msg; do
  echo "ALERT: $msg" | mail -s "Disk alert on $(hostname)" ops@example.com
done
```

---

# 15. Containers Internals: cgroups and namespaces

## 🟡 Medium

### Q1. What are namespaces and cgroups?
- **Namespaces** = *isolation* (what a process can **see**): PID, NET, MNT (mount), UTS (hostname), IPC, USER, CGROUP.
- **cgroups** = *resource control* (what a process can **use**): CPU, memory, I/O, PIDs.
Containers = processes + namespaces + cgroups + a filesystem image. Not a VM; they share the host kernel.

### Q2. Container vs VM?
| | Container | VM |
|---|---|---|
| Kernel | Shared with host | Own kernel |
| Startup | Seconds/ms | Minutes |
| Isolation | Weaker | Stronger |
| Size | MBs | GBs |

### Q3. How do you see the namespaces/cgroup of a process?
`ls -l /proc/<pid>/ns`, `lsns`, `cat /proc/<pid>/cgroup`, `systemd-cgls`, `systemd-cgtop`, enter a container's namespace with `nsenter -t <pid> -n -m -p`.

## 🔴 Hard

### Q4. A container is CPU throttled although the node has idle CPU. Why?
CPU **limits** (cfs quota) throttle the container each scheduling period even if CPU is free. Check `cpu.stat` (`nr_throttled`), Kubernetes limits. Fix: raise/remove CPU limit (keep requests), tune for multithreaded apps.

### Q5. Why does `free` in a container show host memory?
`/proc/meminfo` isn't namespaced by default; cgroup limits are the real boundary. Read `/sys/fs/cgroup/memory.max` and `memory.current` (cgroup v2). Java 10+ and modern runtimes are container-aware.

### Q6. What are cgroup v1 vs v2?
v1: separate hierarchy per controller. v2: **single unified hierarchy**, better memory/IO accounting, used by default in RHEL 9, Ubuntu 22.04+. Check `stat -fc %T /sys/fs/cgroup` (`cgroup2fs` = v2).

---

# 16. Troubleshooting Scenarios

### S1. Server is very slow – what do you do in the first 5 minutes?
```bash
uptime                                  # load trend
top -c  (or htop)                       # top CPU/mem processes
vmstat 1 5                              # r, b, si, so, wa
free -h ; df -h ; df -i                 # memory, disk, inodes
iostat -xz 1 3                          # disk saturation
dmesg -T | tail -30                     # OOM, disk errors
ss -s                                   # socket summary
journalctl -p err --since "1 hour ago"
```
Then dive into whichever resource is saturated and which process owns it.

### S2. Disk is 100% full on `/var`.
1. `df -h /var ; df -i /var`
2. `du -xh /var --max-depth=2 | sort -rh | head -20`
3. Large logs: compress/truncate (`> file.log` instead of `rm` if app holds it open); `journalctl --vacuum-size=500M`; `dnf clean all`.
4. Check deleted-but-open files: `lsof +L1`.
5. Fix root cause: logrotate, bigger LV (`lvextend -r`), alerts at 80%.

### S3. Application crashed with "Out of memory".
`dmesg -T | grep -i -E "oom|killed process"` → which process was killed and why → check `free -h`, cgroup limit, leaks (RSS trend) → add memory/limits/swap, tune app heap, fix leak, set `oom_score_adj` for critical services.

### S4. "Too many open files".
`ulimit -n`, `cat /proc/<pid>/limits`, `ls /proc/<pid>/fd | wc -l`, `lsof -p <pid> | awk '{print $5}' | sort | uniq -c` (types: sockets vs files). Raise `LimitNOFILE` in unit, check `fs.file-max`, **and** fix leaks (unclosed connections/files).

### S5. Load average is 30 on an 8-core server but CPU idle is 70%.
Tasks stuck in **D state** (I/O wait). `ps -eo state,pid,wchan:20,cmd | awk '$1=="D"'`, `iostat -x`, check NFS/SAN/cloud disk throttling, dmesg for I/O errors.

### S6. One CPU core is at 100% while others are idle.
Single-threaded process (`top -H`, `pidstat -t`), IRQ imbalance (`/proc/interrupts`, irqbalance), or process pinned with `taskset`.

### S7. Cannot SSH, but server responds to ping.
Port 22 closed/firewall/NSG (`nc -zv host 22`), sshd down (console: `systemctl status sshd`), host key/permission issue, disk full (sshd can't write), `MaxStartups`, SELinux context, IP banned by fail2ban, PAM account locked.

### S8. After reboot, the server drops into emergency mode.
Check `journalctl -xb`; usually `/etc/fstab` entry invalid. Fix with remount rw, correct UUID or add `nofail`, `systemctl daemon-reload`, reboot.

### S9. Service is "active (running)" but not responding.
`ss -tulnp` (listening?), app log, thread dump (Java: `jstack`), connection pool exhaustion (many CLOSE_WAIT / waiting threads), DB reachable?, resource limits, `strace -p`, health endpoint with `curl -v`.

### S10. Clock drift / time sync issues (certificate, Kerberos, log mismatch).
`timedatectl`, `chronyc tracking`, `chronyc sources -v`; fix NTP servers in `/etc/chrony.conf`, firewall UDP 123, VM time sync with hypervisor. Kerberos fails if skew > 5 minutes.

### S11. Application cannot write to a directory although permissions look right.
Check in order: owner/mode (`ls -ld`), **SELinux label** (`ls -Zd`, `ausearch -m avc`), parent directory execute bit, mount options (`ro`, `noexec`), disk full / inode full, ACLs (`getfacl`), immutable attribute (`lsattr`), systemd `ProtectSystem=`/`ReadWritePaths=` in the unit.

### S12. DNS works for some names but is slow or fails.
`dig example.com` (query time), `resolvectl status`, check `/etc/resolv.conf` order, first DNS server down causes 5s delays, `search` domains/`ndots`, firewall to DNS (UDP/TCP 53), `nscd/sssd` caches. In Kubernetes, check CoreDNS.

### S13. High number of processes/zombies after a script runs.
Parent not reaping children (`ps -eo stat,ppid,pid,cmd | grep '^Z'`), fix script with `wait`, restart parent; in containers use a proper init (`tini`, `--init`).

### S14. Server rebooted unexpectedly. How do you find the cause?
`last -x | head`, `journalctl --list-boots`, `journalctl -b -1 -e` (end of previous boot), `dmesg`, `/var/crash` (kdump), hardware logs (iDRAC/ILO, cloud serial console, Azure/AWS maintenance events), OOM/panic messages, power failure, auto-update with reboot (`needs-restarting`).

---

# 17. Quick Command Cheat Sheet

| Need | Command |
|---|---|
| Who is logged in | `w`, `who`, `last` |
| Uptime and load | `uptime` |
| Top memory processes | `ps aux --sort=-%mem \| head` |
| Top CPU processes | `ps aux --sort=-%cpu \| head` |
| Threads of a process | `ps -eLf`, `top -H -p PID` |
| Open files of a process | `lsof -p PID` |
| Who uses a port | `ss -tulnp \| grep :PORT` |
| System calls of a process | `strace -f -p PID` |
| Disk space / inodes | `df -hT`, `df -i` |
| Biggest directories | `du -xh / --max-depth=1 \| sort -rh \| head` |
| Deleted but open files | `lsof +L1` |
| Disk I/O | `iostat -xz 1` |
| Memory info | `free -h`, `vmstat 1` |
| OOM events | `dmesg -T \| grep -i oom` |
| Kernel errors | `journalctl -k -p err` |
| Failed services | `systemctl --failed` |
| Service logs | `journalctl -u SERVICE -f` |
| SELinux denials | `ausearch -m avc -ts recent` |
| Network capture | `tcpdump -i any -nn port PORT` |
| DNS lookup | `dig +short NAME` |
| Limits of a process | `cat /proc/PID/limits` |
| Java thread dump | `jstack -l PID` or `kill -3 PID` |
| Package owner of file | `rpm -qf /path` |
| Boot time analysis | `systemd-analyze blame` |

### Memory tricks
- **Load average** = running + waiting for CPU + stuck in disk I/O (D).
- **Zombie** = dead, waiting for parent. Kill the parent, not the zombie.
- **CLOSE_WAIT** = *our* app forgot to close. **TIME_WAIT** = normal.
- **`available`** memory matters, not `free`.
- **xfs** grows only, **ext4** grows and shrinks.
- **`mv`** keeps SELinux label, **`cp`** takes the new one.
- **limits.conf** is for logins, **LimitNOFILE** is for systemd services.
- **Refused** = nothing listening. **Timeout** = dropped on the way.

---

### How to use this guide
1. Read **Easy** and say each answer out loud in your own words.
2. For **Medium**, practice the commands on a test VM (Rocky/AlmaLinux/Ubuntu).
3. For **Hard** and **Scenarios**, simulate failures (fill a disk, kill -STOP a process, break fstab, exhaust ulimit) and fix them.
4. In interviews, narrate your approach: *"I'd first check X to confirm, then Y to narrow down, then fix and add monitoring so it doesn't repeat."*

Good luck! 🐧
