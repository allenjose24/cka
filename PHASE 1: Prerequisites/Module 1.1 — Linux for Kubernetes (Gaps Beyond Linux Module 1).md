# Module 1.1 — Linux for Kubernetes (Gaps Beyond Linux Module 1)
> Part of: **CKA Mastery Roadmap — Phase 1 (Prerequisites)**
> Learning mode: Basic → Intermediate → Advanced, in one continuous ladder
> Assumes done: *Linux Module 1 — Linux Foundations → Kernel Internals* (boot process, FHS, navigation, package management basics, systemd basics, /proc and /sys, syscalls, kernel modules). **This file does not repeat those topics**; it adds what Kubernetes administration needs on top.
> Feeds competencies: C2 (prepare infrastructure) · C23–C26 (node, component, resource, log troubleshooting) · supports C3–C5
> Tags: **[OS]** = Operating Systems · **[CN]** = Networking · **[SEC]** = Security · **[PERF]** = Performance · **[SE]** = Software Engineering practice · **[EXAM-HOT]** = high-value for the exam · **[TRAP]** = classic point-loser · **[MISSED]** = commonly overlooked · **[SPEED]** = exam-speed skill · **[VER]** = version-sensitive
 
---
 
## 0. How to use this file
This is a **topic map**, not a tutorial. For every leaf node:
1. Learn the concept (man page / article / docs).
2. Run the related command(s) yourself on a node of your lab cluster (Module 0.2).
3. Write one line in your own words explaining "why this exists, and where Kubernetes depends on it."
4. Check it off.
 
**Mindset:** Kubernetes is a control system sitting on top of Linux. When a pod is killed with exit code 137, a node goes NotReady, or a volume won't mount, the real cause is almost always a Linux fact. Every section below ends in a "Kubernetes tie-in" so the link is explicit.
 
---
 
## 1. Mindmap Overview
 
```
MODULE 1.1: LINUX FOR KUBERNETES
│
├── 1. Processes & Signals                                          [OS]
│   ├── Process model
│   │   ├── PID, PPID, process tree (`ps -ef --forest`, `pstree`)
│   │   ├── Process states (R, S, D, T, Z) and what each means
│   │   ├── Zombies and orphans; reaping; who adopts orphans (PID 1)
│   │   ├── Foreground vs background, `&`, `jobs`, `fg`, `bg`, `nohup`, `disown`
│   │   └── Threads vs processes (`ps -eLf`, `/proc/<pid>/task`)
│   ├── Inspecting processes
│   │   ├── `ps` (aux, -ef, -o custom columns, --sort), `top`, `htop`
│   │   ├── `pgrep`, `pkill`, `pidof`
│   │   ├── `/proc/<pid>/` files: cmdline, environ, status, limits, fd/, cwd, exe, cgroup, ns/   [MISSED]
│   │   └── `lsof`, `fuser` (who has a file/port open)
│   ├── Signals
│   │   ├── Common signals: SIGHUP(1), SIGINT(2), SIGQUIT(3), SIGKILL(9), SIGTERM(15), SIGSTOP, SIGCONT, SIGCHLD, SIGUSR1/2
│   │   ├── Catchable vs uncatchable (SIGKILL and SIGSTOP cannot be handled)
│   │   ├── `kill`, `kill -l`, `killall`
│   │   ├── Exit codes: 0, 1, 2, 126, 127, 128+n  →  137 = 128+9 (SIGKILL), 143 = 128+15 (SIGTERM)   [EXAM-HOT]
│   │   └── `$?`, `echo $?`, exit code conventions in scripts
│   ├── Special role of PID 1
│   │   ├── Why PID 1 does not get default signal handlers
│   │   ├── Why shells/scripts as container entrypoints swallow SIGTERM  [TRAP]
│   │   ├── Zombie reaping inside containers (init processes: tini awareness)
│   │   └── `exec` in entrypoint scripts so the app becomes PID 1
│   ├── Priority & scheduling basics: `nice`, `renice`, `ionice`, CFS idea, run queue / load average   [PERF]
│   └── Kubernetes tie-in: pod termination flow (SIGTERM → grace period → SIGKILL), exit codes in `describe pod`, CrashLoopBackOff diagnosis, kubelet/containerd process checks
│
├── 2. Resource Control: cgroups, Namespaces, Limits, OOM           [OS] [PERF]
│   ├── cgroups
│   │   ├── What a cgroup is: a hierarchy that accounts for and limits resources
│   │   ├── cgroup v1 vs v2 (unified hierarchy) and how to tell which one a host uses (`stat -fc %T /sys/fs/cgroup`)   [EXAM-HOT]
│   │   ├── Controllers: cpu, memory, io, pids, cpuset
│   │   ├── Browsing `/sys/fs/cgroup`, reading memory.max / memory.current / cpu.max / cpu.stat / pids.max
│   │   ├── systemd and cgroups: slices, scopes, services; `systemd-cgls`, `systemd-cgtop`
│   │   └── cgroup driver: `systemd` vs `cgroupfs` — why kubelet and container runtime must agree  [TRAP]
│   ├── CPU limits in practice
│   │   ├── CFS quota/period → throttling (`cpu.stat` nr_throttled) vs CPU shares/weight for requests
│   │   └── Why CPU limits cause latency without killing the process  [PERF]
│   ├── Memory limits in practice
│   │   ├── RSS vs cache vs working set; page cache accounting
│   │   ├── The OOM killer: global OOM vs cgroup OOM; `oom_score`, `oom_score_adj`; `dmesg | grep -i oom`
│   │   ├── Why exit code 137 + "OOMKilled" appear together
│   │   └── Swap and why Kubernetes traditionally requires it off  [VER]
│   ├── Namespaces (overview here, deep dive in Module 1.4)
│   │   ├── pid, net, mnt, uts, ipc, user, cgroup, time
│   │   ├── `lsns`, `/proc/<pid>/ns/*`, `nsenter`, `unshare`
│   │   └── `ip netns` (network namespaces) — preview for CNI debugging   [CN]
│   ├── Limits and quotas
│   │   ├── `ulimit -a`, soft vs hard, `/etc/security/limits.conf`, systemd `LimitNOFILE`
│   │   ├── File descriptor limits (`fs.file-max`, `/proc/sys/fs/file-nr`)
│   │   ├── PID limits (`pids.max`, `kernel.pid_max`, `kernel.threads-max`)
│   │   └── inotify limits (`fs.inotify.max_user_watches`, `max_user_instances`) — "too many open files" on busy nodes  [MISSED]
│   └── Kubernetes tie-in: requests/limits translate to cgroup settings; QoS classes → oom_score_adj; eviction and OOMKilled; kubelet `cgroupDriver`
│
├── 3. Users, Permissions & Access Control                           [SEC] [OS]
│   ├── Identity: UID, GID, supplementary groups, `id`, `/etc/passwd`, `/etc/group`, `/etc/shadow`
│   ├── Permissions
│   │   ├── rwx for user/group/other; numeric and symbolic `chmod`; directories vs files semantics
│   │   ├── `chown`, `chgrp`, recursive flags
│   │   ├── `umask` and default permissions
│   │   ├── Special bits: setuid, setgid, sticky bit
│   │   └── ACLs (`getfacl`, `setfacl`) — awareness
│   ├── Privilege escalation
│   │   ├── `sudo`, `sudo -i`, `sudo -u`, `/etc/sudoers`, `visudo`, sudoers.d drop-ins
│   │   ├── `su -` vs `sudo -i`
│   │   └── Passwordless sudo for lab users and why not in production  [SEC]
│   ├── Linux capabilities: what they are, `capsh --print`, `getcap`/`setcap`, common ones (NET_ADMIN, NET_BIND_SERVICE, SYS_ADMIN, CHOWN, DAC_OVERRIDE)
│   ├── Mandatory access control (awareness): SELinux vs AppArmor, modes, where each is used (RHEL vs Ubuntu)
│   ├── seccomp (awareness): syscall filtering   [OS]
│   ├── Running as non-root and file ownership on mounted volumes
│   └── Kubernetes tie-in: SecurityContext (runAsUser, runAsNonRoot, fsGroup, capabilities, seccomp), "permission denied" on volumes, kubeconfig/PKI file permissions on control-plane nodes, `sudo -i` on exam nodes  [EXAM-HOT]
│
├── 4. Filesystems, Disks & Storage Basics                           [OS] [PERF]
│   ├── Discovery: `lsblk`, `blkid`, `fdisk -l`, `df -h`, `df -i`, `du -sh`, `findmnt`
│   ├── Mounting
│   │   ├── `mount`, `umount`, mount options (ro, noexec, nosuid, nodev, defaults)
│   │   ├── `/etc/fstab` syntax; UUID vs device names; `mount -a`; broken fstab = failed boot  [TRAP]
│   │   ├── Bind mounts (`mount --bind`) — how container volumes work conceptually
│   │   ├── tmpfs and `/dev/shm` (memory-backed filesystems)
│   │   └── Mount propagation (private, shared, slave) — awareness
│   ├── Filesystem types: ext4, xfs, overlayfs (container image layers), NFS (awareness), tmpfs
│   ├── Creating storage: `mkfs`, partitioning basics, LVM concepts (PV/VG/LV — not the same as Kubernetes PV!)  [TRAP]
│   ├── Inodes: what they are, inode exhaustion (`df -i`) while `df -h` shows free space  [MISSED]
│   ├── Deleted-but-open files keep consuming disk (`lsof +L1`)  [MISSED]
│   ├── Disk usage triage: `du -xh --max-depth=1 / | sort -h`, finding big files/dirs, log growth, image/container layer growth
│   ├── I/O performance: `iostat`, `iotop`, latency vs throughput; why etcd needs fast disks  [PERF]
│   ├── Block vs file vs object storage concepts (sets up Phase 5)
│   └── Kubernetes tie-in: DiskPressure/eviction, `/var/lib/containerd`, `/var/lib/kubelet`, `/var/log/pods`, emptyDir/hostPath, PV/PVC access modes, mount errors (`FailedMount`), etcd data dir performance
│
├── 5. Text & Data Tooling (command-line fluency)                    [SPEED]
│   ├── Viewing/searching: `grep` (-i -v -n -r -E -w -A -B -C), `egrep`, `zgrep`, `less` search, `head`/`tail -f`/`tail -n`
│   ├── Stream editing: `sed` (substitute, delete lines, in-place -i, address ranges), `awk` (fields, patterns, -F, printf), `tr`, `cut`
│   ├── Sorting/counting: `sort` (-n -r -k -u -h), `uniq -c`, `wc`, `column -t`
│   ├── Composition: pipes, redirection (`>`, `>>`, `2>`, `2>&1`, `&>`), `tee`, `xargs` (-I{}, -n, -P), process substitution `<( )`
│   ├── Here-docs and here-strings (`<<EOF`, `<<'EOF'`, `<<<`) — quoting differences  [TRAP]
│   ├── Diff and compare: `diff -u`, `cmp`, `comm`, `sdiff`
│   ├── Watching: `watch -n1`, `watch -d`
│   ├── JSON/YAML at the CLI (preview of Module 1.5): `jq`, `yq` awareness
│   ├── Regular expressions essentials (BRE vs ERE, anchors, classes, quantifiers, greedy vs lazy)   [DM]
│   └── Kubernetes tie-in: `kubectl get ... | grep`, `awk '{print $1}'` for names, `xargs kubectl delete`, `--sort-by` vs `sort`, writing results to exact file paths for exam tasks  [EXAM-HOT]
│
├── 6. Remote Access & File Transfer Tooling                          [SEC]
│   ├── SSH
│   │   ├── Key pairs (`ssh-keygen`, key types), `ssh-copy-id`, `authorized_keys`, permissions required on `~/.ssh`  [TRAP]
│   │   ├── `~/.ssh/config` (Host, HostName, User, IdentityFile, ProxyJump)
│   │   ├── Agent forwarding, port forwarding (-L, -R, -D) — preview for `kubectl port-forward` thinking
│   │   ├── Host keys and `known_hosts`; what changes when you clone/rebuild a VM  [MISSED]
│   │   └── `sshd_config` essentials (PasswordAuthentication, PermitRootLogin)
│   ├── File transfer: `scp`, `rsync` (-avz, --delete, trailing slash semantics  [TRAP]), `sftp`
│   ├── Archives & compression: `tar` (c x t v z f j J -C), `gzip`, `xz`, `zip`
│   ├── HTTP clients: `curl` (-s -S -v -I -X -H -d -k -o -L --resolve --max-time), `wget`
│   ├── Encoding & checksums: `base64` (-d, -w0), `sha256sum`, `md5sum`  — base64 is encoding, not encryption  [SEC]
│   ├── Network quick checks: `ping`, `nc -zv`, `ss -tulpn` (deep dive in Module 1.2)
│   └── Kubernetes tie-in: SSH to nodes during tasks, `scp` of manifests/backup files, `base64 -d` for Secrets, `curl` against Services/NodePorts, etcd snapshot file handling
│
├── 7. Services, Logging & Time                                       [OS]
│   ├── systemd beyond the basics (builds on Module 1 §7)
│   │   ├── Drop-in overrides: `systemctl edit`, `/etc/systemd/system/<unit>.service.d/*.conf`  — kubelet's `10-kubeadm.conf`  [EXAM-HOT]
│   │   ├── `systemctl cat`, `show`, `list-units --failed`, `is-active`, `is-enabled`, `mask`
│   │   ├── `daemon-reload` after changing unit files — and forgetting it  [TRAP]
│   │   ├── Environment files (`EnvironmentFile=`) — kubelet's `kubeadm-flags.env`
│   │   ├── Restart policies, `systemd-analyze`, ordering (`After=`, `Requires=`, `Wants=`)
│   │   └── Dependency/boot problems: `systemctl list-dependencies`, rescue/emergency awareness
│   ├── journald/journalctl
│   │   ├── Filters: `-u`, `-b`, `-p`, `--since/--until`, `-f`, `-n`, `-k`, `-o json|short-precise|cat`, `--no-pager`, `-r`
│   │   ├── Persistent vs volatile journal (`/var/log/journal`), size limits, `journalctl --disk-usage`, vacuum
│   │   └── Reading kubelet and containerd logs fast: `journalctl -u kubelet -xe`, `-u containerd`   [EXAM-HOT]
│   ├── Classic logs: `/var/log/syslog`, `/var/log/messages`, `dmesg`, logrotate basics
│   ├── Scheduled jobs: `cron` (crontab syntax, `/etc/cron.d`), systemd timers (recap) — and Kubernetes CronJob uses the same cron syntax  [DM]
│   └── Time & clocks                                                  [SEC] [MISSED]
│       ├── `timedatectl`, timezone vs UTC, NTP concept, `chrony` (`chronyc tracking`, `sources`) vs `systemd-timesyncd`
│       ├── Clock skew effects: TLS certificate validity (not-yet-valid / expired), etcd and Raft leases, token expiry, log ordering
│       └── Kubernetes tie-in: kubeadm join failures from skew, `x509: certificate has expired or is not yet valid`, node lease heartbeat issues
│
├── 8. Package Management for kubeadm Nodes                           [OS]
│   ├── apt in depth (builds on Module 1 §6)
│   │   ├── Repositories: `/etc/apt/sources.list`, `sources.list.d/*.list` and `.sources` (deb822)
│   │   ├── Signing keys: keyrings in `/etc/apt/keyrings`, `signed-by=` (apt-key is deprecated)   [SEC] [VER]
│   │   ├── Version control: `apt-cache madison`, `apt-cache policy`, `apt install pkg=version`
│   │   ├── Pinning: `apt-mark hold/unhold/showhold`, `/etc/apt/preferences.d`
│   │   ├── Upgrading selectively: `apt-get install --only-upgrade`, `apt-get update` vs `upgrade` vs `dist-upgrade`
│   │   └── Unattended upgrades silently updating kubelet/containerd  [MISSED] [TRAP]
│   ├── dpkg: `dpkg -l`, `dpkg -L`, `dpkg -S`, `dpkg -s`, reading what files a package owns
│   ├── RHEL-family equivalents (awareness): `dnf versionlock`, `yum`, `rpm -qa`, `rpm -ql`, repo files in `/etc/yum.repos.d`
│   ├── Per-minor Kubernetes package repositories (one repo per minor version)  [VER] [MISSED]
│   ├── Installing containerd from distro vs vendor repository (version differences)  [VER]
│   ├── Snap packages (awareness) and why they are avoided for node components
│   └── Kubernetes tie-in: kubeadm upgrade procedure installs a specific kubeadm/kubelet/kubectl version with holds toggled  [EXAM-HOT]
│
├── 9. Kernel Preparation for Kubernetes Nodes                        [OS] [CN]
│   ├── Swap
│   │   ├── Why historically disabled (scheduler memory accounting, predictability)  [VER]
│   │   ├── `swapon --show`, `free -h`, `swapoff -a`, commenting swap in `/etc/fstab`, swap files vs partitions, systemd swap units
│   │   └── Persistence across reboot  [TRAP]
│   ├── Kernel modules
│   │   ├── `overlay` (container layers) and `br_netfilter` (bridged traffic visible to iptables)
│   │   ├── `lsmod`, `modprobe`, `modinfo`; persisting with `/etc/modules-load.d/*.conf`
│   │   └── Other modules seen in practice: `ip_vs*` (IPVS mode), `nf_conntrack`, `vxlan`
│   ├── sysctl
│   │   ├── `net.ipv4.ip_forward = 1`
│   │   ├── `net.bridge.bridge-nf-call-iptables = 1`, `net.bridge.bridge-nf-call-ip6tables = 1`
│   │   ├── Persistence: `/etc/sysctl.d/*.conf`, `sysctl --system`, `sysctl -p`; runtime vs persistent
│   │   ├── Verification: `sysctl net.ipv4.ip_forward`, reading `/proc/sys/...`
│   │   └── Other tunables seen in practice: `vm.max_map_count`, `fs.inotify.*`, `net.netfilter.nf_conntrack_max`, `net.ipv4.conf.all.rp_filter`, `kernel.panic_on_oops`  [PERF]
│   ├── Firewall interplay: ufw/firewalld/iptables/nftables — disable vs open required ports (list in Module 1.6)  [CN]
│   ├── cgroup v2 requirement/readiness check and kernel version awareness  [VER]
│   ├── Hostnames, `/etc/hosts`, `hostnamectl`, `/etc/machine-id`, `product_uuid` (node identity — recap from Module 0.2)
│   └── Kubernetes tie-in: kubeadm preflight errors (`bridge-nf-call-iptables`, `ip_forward`, swap), nodes NotReady after reboot because settings weren't persisted  [EXAM-HOT]
│
├── 10. Node Triage Toolkit (when a node misbehaves)                  [PERF] [EXAM-HOT]
│   ├── Quick health: `uptime` (load), `top`/`htop`, `free -h`, `vmstat 1`, `iostat -xz 1`, `df -h`/`df -i`, `dmesg -T | tail`
│   ├── Who is using what: `ps aux --sort=-%mem | head`, `ps aux --sort=-%cpu | head`, `lsof -p <pid>`, `ss -tulpn`
│   ├── Kernel messages: `dmesg`, `journalctl -k` — OOM kills, disk errors, network driver issues, cgroup warnings
│   ├── Service checks: `systemctl status`/`is-active` for kubelet and containerd; `journalctl -u ...` for causes
│   ├── Triage ladders
│   │   ├── CPU high → who? throttling? runaway? → fix
│   │   ├── Memory pressure → OOM events? page cache vs RSS? leak? → fix
│   │   ├── Disk full → df/du/lsof +L1/inodes → clean logs, images, deleted-open files
│   │   └── Network slow/unreachable → link/IP/route/DNS/port (Module 1.2)
│   ├── USE method (Utilization, Saturation, Errors) as a checklist  [PERF]
│   └── Kubernetes tie-in: map each Linux finding to a Kubernetes symptom (NotReady, Evicted, OOMKilled, ImageGC, DiskPressure)
│
├── 11. Shell Scripting for Labs & the Exam                           [SE] [SPEED]
│   ├── Variables, quoting (single vs double vs none), `export`, arrays (awareness), arithmetic
│   ├── Conditionals: `[ ]` vs `[[ ]]`, file tests (-f -d -e -s), string/number comparisons
│   ├── Loops: `for` over lists/files/nodes, `while read`, `seq`, brace expansion `{1..5}`
│   ├── Command substitution `()`,exitcodes`?`, `&&` / `||`, `set -euo pipefail` (for lab scripts)
│   ├── Functions, arguments (`1`,`@`), `shift`
│   ├── Here-docs to generate YAML files
│   ├── Looping over nodes: `for n in cp1 w1 w2; do ssh $n '...'; done`
│   ├── Common traps: unquoted variables, spaces in names, `$` expansion inside here-docs, aliases not expanding in scripts  [TRAP]
│   ├── Shellcheck (awareness) and idempotent scripts  [SE]
│   └── Kubernetes tie-in: generating many objects quickly, loops with `kubectl`, exam-time one-liners, lab setup/validation scripts (Module 0.2)
│
└── 12. Module 1.1 Capstone Checkpoint
   ├── Task: On a node, run a process tree walk — find kubelet, containerd, and one container process; map the container process's cgroup and namespaces
   ├── Task: Trigger and diagnose an OOM kill in a memory-limited cgroup/container; confirm 137 and the dmesg trace
   ├── Task: Write a systemd drop-in override for a service, `daemon-reload`, and prove it applied (`systemctl cat`)
   ├── Task: Break and fix kernel prep (re-enable swap, unload `br_netfilter`, set `ip_forward=0`), then restore persistently
   ├── Task: Fill a disk with logs AND a deleted-open file; find and fix both
   └── Task: Write a script that SSHes to all nodes and prints kubelet/containerd status, clock offset, swap state and free disk
```
 
---
 
## 2. Detailed Topic Table (Basic → Intermediate → Advanced)
 
| # | Topic | Level | Tag | Key Commands / Files |
|---|-------|-------|-----|----------------------|
| 1 | Process tree, states, zombies, orphans | Basic | [OS] | `ps -ef --forest`, `pstree`, `top` |
| 2 | Foreground/background jobs | Basic | — | `jobs`, `fg`, `bg`, `nohup` |
| 3 | Signals and exit codes (137/143) | Basic/Intermediate | [OS][EXAM-HOT] | `kill -l`, `kill -TERM`, `echo $?` |
| 4 | PID 1 behavior and entrypoint signal handling | Intermediate | [OS][TRAP] | `exec`, tini (awareness) |
| 5 | `/proc/<pid>` as a debugging surface | Intermediate | [OS][MISSED] | `/proc/<pid>/{cmdline,environ,limits,cgroup,ns,fd}` |
| 6 | cgroups v1 vs v2, controllers, systemd slices | Intermediate/Advanced | [OS][EXAM-HOT] | `stat -fc %T /sys/fs/cgroup`, `systemd-cgls` |
| 7 | CPU throttling vs memory OOM | Intermediate/Advanced | [OS][PERF] | `cpu.stat`, `memory.max`, `dmesg` |
| 8 | Namespaces overview | Intermediate | [OS] | `lsns`, `nsenter`, `unshare` |
| 9 | ulimit, fd/pid/inotify limits | Intermediate | [OS][MISSED] | `ulimit -a`, `/proc/sys/fs/*` |
| 10 | Users, groups, permissions, umask, special bits | Basic | [SEC] | `id`, `chmod`, `chown`, `umask` |
| 11 | sudo, sudoers, `sudo -i` | Basic | [SEC] | `visudo`, `/etc/sudoers.d/` |
| 12 | Capabilities, seccomp, SELinux/AppArmor (awareness) | Intermediate | [SEC] | `capsh --print`, `getcap` |
| 13 | Disk discovery, mounts, fstab | Basic/Intermediate | [OS] | `lsblk`, `findmnt`, `/etc/fstab` |
| 14 | Bind mounts, tmpfs, overlayfs | Intermediate | [OS] | `mount --bind`, `/dev/shm` |
| 15 | Inodes, inode exhaustion, deleted-open files | Intermediate | [OS][MISSED] | `df -i`, `lsof +L1` |
| 16 | LVM concepts vs Kubernetes PV naming | Intermediate | [TRAP] | `pvs`, `vgs`, `lvs` |
| 17 | Disk usage and I/O triage | Intermediate | [PERF] | `du`, `iostat`, `iotop` |
| 18 | grep/sed/awk/sort/uniq/cut/tr/xargs fluency | Basic/Intermediate | [SPEED] | — |
| 19 | Redirection, tee, here-docs, process substitution | Intermediate | [SPEED][TRAP] | `2>&1`, `<<'EOF'` |
| 20 | Regex essentials | Intermediate | [DM] | `grep -E` |
| 21 | SSH keys, config, ProxyJump, host keys | Basic/Intermediate | [SEC][TRAP] | `~/.ssh/config`, `ssh-keygen` |
| 22 | scp/rsync/tar/curl/base64 | Basic | [SPEED] | `rsync -avz`, `tar xzf`, `base64 -d` |
| 23 | systemd drop-ins, environment files, daemon-reload | Intermediate | [OS][EXAM-HOT] | `systemctl edit`, `cat` |
| 24 | journalctl filtering and persistence | Intermediate | [EXAM-HOT] | `journalctl -u kubelet -xe` |
| 25 | cron syntax and systemd timers | Basic/Intermediate | [DM] | `crontab -e`, `systemctl list-timers` |
| 26 | Time sync and clock-skew failures | Intermediate | [SEC][MISSED] | `timedatectl`, `chronyc tracking` |
| 27 | apt keyrings, signed-by, version pinning, holds | Intermediate | [SEC][VER] | `apt-mark hold`, `apt-cache madison` |
| 28 | Unattended upgrades risk | Intermediate | [MISSED][TRAP] | `/etc/apt/apt.conf.d/20auto-upgrades` |
| 29 | Swap off — runtime and persistent | Basic | [OS][TRAP] | `swapoff -a`, `/etc/fstab` |
| 30 | Kernel modules + sysctls for k8s, persisted | Intermediate | [OS][CN][EXAM-HOT] | `/etc/modules-load.d/`, `/etc/sysctl.d/`, `sysctl --system` |
| 31 | Firewall interplay (ufw/iptables/nftables) | Intermediate | [CN] | `ufw status`, `iptables -S` |
| 32 | Node triage: CPU/memory/disk/network ladders | Advanced | [PERF][EXAM-HOT] | `vmstat`, `iostat`, `dmesg -T` |
| 33 | USE method | Advanced | [PERF] | — |
| 34 | Shell scripting: quoting, loops, functions, safety flags | Intermediate | [SE][SPEED] | `set -euo pipefail` |
| 35 | Multi-node loops and validation scripts | Advanced | [SE] | `for n in ...; do ssh ...` |
 
---
 
## 3. Concept Deep-Dive Notes (fill in as you learn)
 
### 3.1 Processes & Signals
- [ ] What is the difference between SIGTERM and SIGKILL, and which one can an application ignore? **[OS]**
- [ ] Why does exit code 137 mean "killed by SIGKILL"? Derive it from the 128+n rule. **[EXAM-HOT]**
- [ ] Why does a shell-script entrypoint often fail to shut down gracefully in a container, and how does `exec` fix it? **[TRAP]**
- [ ] What is a zombie process, and who is responsible for reaping it?
 
### 3.2 Resource Control
- [ ] How do you tell whether a host runs cgroup v1 or v2, and why does it matter for the kubelet's cgroup driver? **[EXAM-HOT]**
- [ ] Explain, in terms of cgroup files, the difference between a CPU limit (throttle) and a memory limit (kill).
- [ ] What is `oom_score_adj`, and how does it relate to Kubernetes QoS classes?
- [ ] What breaks when `fs.inotify.max_user_instances` is too low? **[MISSED]**
 
### 3.3 Users & Permissions
- [ ] Why can't a file with mode `600` owned by root be read by a non-root container user, even with `fsGroup`? (Reason from UID/GID/mode.) **[SEC]**
- [ ] What does a capability give you that "being root" does not, and vice versa? **[SEC]**
- [ ] Why does `sudo -i` matter when working on exam nodes?
 
### 3.4 Filesystems & Disks
- [ ] `df -h` shows free space but writes fail — name two causes and how to detect each. **[MISSED]**
- [ ] Why can deleting a huge log file not free any space, and how do you fix it? **[MISSED]**
- [ ] Which directories grow on a Kubernetes node and cause DiskPressure? Where do you look first?
- [ ] Why are LVM PV/LV and Kubernetes PV/PVC unrelated? **[TRAP]**
 
### 3.5 Tooling Fluency
- [ ] Write one-liners: list all pod names only; delete all pods matching a pattern; count restarts per pod; print the third column sorted numerically.
- [ ] What is the difference between `<<EOF` and `<<'EOF'`? Where does it bite when generating YAML? **[TRAP]**
- [ ] What does the trailing slash do in `rsync src/ dst/` vs `rsync src dst/`? **[TRAP]**
 
### 3.6 Services, Logs & Time
- [ ] How does kubelet's `10-kubeadm.conf` drop-in combine with `kubeadm-flags.env`? Trace where each flag originates. **[EXAM-HOT]**
- [ ] You edited a unit file but behavior didn't change — what step did you forget? **[TRAP]**
- [ ] How can a 5-minute clock skew make a perfectly valid certificate "expired"? **[SEC]**
 
### 3.7 Packages & Kernel Prep
- [ ] Why are kubelet/kubeadm/kubectl held with `apt-mark hold`, and when do you temporarily unhold? **[EXAM-HOT]**
- [ ] Which two kernel modules and which sysctls does kubeadm preflight check, and what does each enable? **[CN]**
- [ ] A node comes back NotReady after reboot with no config changes — list three persistence mistakes that explain it. **[TRAP]**
 
### 3.8 Triage & Scripting
- [ ] Given "node NotReady", what is your first five-command Linux triage sequence?
- [ ] Why does `set -euo pipefail` help lab scripts but can hurt interactive exam shells?
- [ ] How would you script a health report across all nodes in one loop?
 
---
 
## 4. Lab Drills (hands-on, timed)
 
| # | Drill | Target |
|---|-------|--------|
| 1 | `pstree`/`ps --forest`: find kubelet → containerd → a container process; print its cgroup path and namespaces | 5 min |
| 2 | Send SIGTERM/SIGKILL to a test process with and without a trap handler; confirm exit codes 143/137 | 5 min |
| 3 | Run a container whose entrypoint is a shell script with and without `exec`; observe `docker stop`/`crictl stop` timing | 10 min |
| 4 | Create a memory-limited cgroup (or container with a memory limit), allocate memory until OOM; find the evidence in `dmesg` | 10 min |
| 5 | Set a CPU limit and observe `nr_throttled` in `cpu.stat` | 10 min |
| 6 | Fill an `ext4` loop-device filesystem with many tiny files to exhaust inodes; diagnose with `df -i` | 10 min |
| 7 | Delete a large open log file and prove space is not freed; free it via `lsof +L1` | 10 min |
| 8 | Create a drop-in override for a systemd service; verify with `systemctl cat`; forget `daemon-reload` once and observe | 10 min |
| 9 | Run `journalctl` queries: errors from last boot, kubelet since 10 minutes ago, kernel messages only, follow mode | 5 min |
| 10 | Simulate clock skew on one node; observe certificate/join errors; fix with chrony | 15 min |
| 11 | `apt` workflow: list versions, install a specific version, hold, unhold, simulate an upgrade | 10 min |
| 12 | Re-enable swap, unload `br_netfilter`, set `ip_forward=0`, reboot — make the node fail kubeadm preflight; then fix it persistently | 15 min |
| 13 | 20 text-processing one-liners (grep/sed/awk/sort/uniq/xargs) against `kubectl get -A` output | 20 min |
| 14 | `rsync` slash semantics and `tar` extraction drills with `-C` | 10 min |
| 15 | Write the multi-node health script from the capstone | 20 min |
 
---
 
## 5. Capstone Checklist
- [ ] Walked kubelet → containerd → container process and mapped its cgroup + namespaces
- [ ] Reproduced and explained exit codes 137 and 143 from first principles
- [ ] Diagnosed an OOM kill from `dmesg`/journal evidence
- [ ] Wrote a systemd drop-in, applied it, and proved it with `systemctl cat`
- [ ] Reproduced "disk free but cannot write" via inode exhaustion and fixed it
- [ ] Reproduced "deleted file still uses space" and fixed it with `lsof`
- [ ] Applied swap-off, module and sysctl settings **persistently** and survived a reboot
- [ ] Pinned and unpinned kubeadm/kubelet/kubectl with `apt-mark` and `apt install pkg=version`
- [ ] Set up SSH config aliases and passwordless login to all lab nodes
- [ ] Wrote a script that loops over nodes and reports kubelet/containerd status, swap, clock, disk
- [ ] Completed 20 text-processing one-liners without notes
- [ ] One-paragraph summary, in your own words: "Which Linux facts explain the most common Kubernetes node and pod failures, and how do I check each one in under a minute?"
 
---
 
## 6. Portability Note
This file is self-contained and reusable: paste/upload it into any fresh Claude conversation along with the `/topic-map-teacher` skill and ask Claude to "teach me Module 1.1 from this file, one section at a time" to reproduce this exact curriculum and get consistent teaching regardless of prior chat history. It assumes your earlier *Linux Module 1* file has been completed; if not, teach that first.
 

