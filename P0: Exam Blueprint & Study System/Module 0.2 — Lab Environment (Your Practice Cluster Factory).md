# Module 0.2 — Lab Environment (Your Practice Cluster Factory)
> Part of: **CKA Mastery Roadmap — Phase 0 (Exam Blueprint & Study System)**
> Learning mode: Host prep → Single cluster → Multi-cluster exam simulation, in one continuous ladder
> Builds on: Module 0.1 (competency matrix) · Feeds: every later module (all labs run here)
> Tags: **[OS]** = Operating Systems · **[CN]** = Networking · **[SEC]** = Security · **[PERF]** = Performance · **[SE]** = Software Engineering practice · **[SPEED]** = exam-speed skill · **[TRAP]** = classic point-loser · **[MISSED]** = commonly overlooked · **[VER]** = version-sensitive, re-verify

---

## 0. How to use this file
This is a **topic map**, not a tutorial. For every leaf node:
1. Learn the concept (docs / article / video).
2. Do it yourself on your own machine. This module is 100% hands-on.
3. Write one line in your own words explaining "why this exists."
4. Check it off.

**Goal of this module:** by the end you can rebuild a known-good practice cluster from scratch in minutes, run three clusters side by side, switch between them the way the exam forces you to, and break and restore things without fear.

---

## 1. Mindmap Overview

```
MODULE 0.2: LAB ENVIRONMENT
│
├── 1. Lab Strategy
│   ├── Why one environment is not enough
│   ├── The environment matrix
│   │   ├── PRIMARY  — multi-VM kubeadm cluster (VirtualBox + Ubuntu Server 24.04)  ← closest to the exam
│   │   ├── DISPOSABLE — kind multi-node cluster (containers as nodes)               ← fast resets
│   │   ├── OPTIONAL — minikube (awareness only)
│   │   ├── BROWSER LABS — Killercoda / KodeKloud / killer.sh (exam simulator)
│   │   └── OPTIONAL CLOUD — AKS / managed cluster (cost-guarded, awareness of managed-vs-kubeadm differences)
│   ├── Which environment for which module (decision table)
│   └── What "exam-like" means: kubeadm-built, systemd kubelet, static pods, multiple nodes, SSH access   [EXAM-HOT]
│
├── 2. Host Machine Preparation                                  [OS] [PERF]
│   ├── Resource budget
│   │   ├── CPU cores, RAM, disk (SSD vs HDD), free space for snapshots
│   │   ├── How many VMs can run at once (1 cp + 2 workers vs HA: 3 cp + 2 workers + 1 LB)
│   │   └── Reserving host RAM so the host does not swap
│   ├── Hypervisor choice and install
│   │   ├── VirtualBox version + Extension Pack + Guest Additions (when needed)
│   │   ├── Enabling CPU virtualization in BIOS/UEFI (VT-x / AMD-V)
│   │   ├── Hyper-V / WSL2 / Windows features that conflict with VirtualBox  [MISSED]
│   │   └── Apple Silicon / ARM hosts → image architecture differences (awareness)  [VER]
│   ├── Alternatives for awareness: Vagrant (+ VirtualBox provider), Multipass, KVM/libvirt, VMware
│   └── Container engine for kind: Docker / Podman — install, rootless caveats, resource limits
│
├── 3. VM Design (the Node Blueprint)
│   ├── Node roles and naming convention (cp1, cp2, cp3, w1, w2, lb1)
│   ├── Sizing
│   │   ├── kubeadm official minimums (CPU / RAM per node) — verify on kubernetes.io   [VER]
│   │   ├── Comfortable sizing for labs (control plane vs worker)
│   │   └── Disk size and thin provisioning
│   ├── OS: Ubuntu Server 24.04 LTS (minimal install, OpenSSH server, no desktop)
│   ├── Networking design                                       [CN]
│   │   ├── NAT (internet access, same IP on every VM)  ← not usable for node-to-node
│   │   ├── Host-only adapter (stable node-to-node + host-to-node)
│   │   ├── NAT Network / Internal Network / Bridged — trade-offs
│   │   ├── Recommended: adapter 1 = NAT (internet), adapter 2 = host-only (cluster traffic)
│   │   ├── Static IP plan (node subnet) that does NOT overlap pod CIDR or service CIDR   [TRAP]
│   │   ├── Netplan configuration for static addresses (/etc/netplan/*.yaml, `netplan apply`)
│   │   ├── Which NIC kubelet / API server advertise (`--apiserver-advertise-address`, `--node-ip`)  [TRAP]
│   │   └── DNS resolution between nodes (/etc/hosts vs local DNS)
│   ├── Identity requirements for kubeadm nodes                   [OS]
│   │   ├── Unique hostname per node
│   │   ├── Unique MAC address per node
│   │   ├── Unique /sys/class/dmi/id/product_uuid per node
│   │   └── Unique /etc/machine-id per node  [MISSED when cloning]
│   ├── Access
│   │   ├── SSH key-based login from host to all nodes (ssh config aliases)
│   │   ├── Passwordless sudo for the lab user
│   │   └── SSH between nodes (to mimic the exam's "ssh to the node, do work, exit")
│   └── Time sync (chrony / systemd-timesyncd) — clock skew breaks certificates   [SEC] [MISSED]
│
├── 4. Golden Image & Cloning Workflow
│   ├── Why a template VM: build once, clone many
│   ├── What goes INTO the template (OS-level prerequisites only)
│   │   ├── Swap disabled (runtime + persistent in /etc/fstab)
│   │   ├── Kernel modules: overlay, br_netfilter (persisted in /etc/modules-load.d)
│   │   ├── Sysctls: ip_forward, bridge-nf-call-iptables / ip6tables (persisted in /etc/sysctl.d)
│   │   ├── Container runtime installed + configured (containerd, SystemdCgroup = true)  [TRAP]
│   │   ├── crictl configured (runtime endpoint)
│   │   ├── kubeadm / kubelet / kubectl packages at the chosen version, held (`apt-mark hold`)
│   │   ├── Optional: pre-pulled control-plane images (`kubeadm config images pull`)
│   │   └── Helpers: vim, tmux, jq, curl, dnsutils, net-tools, bash-completion
│   ├── What must NOT be baked in: kubeadm init/join state, static IPs, hostname, machine-id
│   ├── Cloning (full clone vs linked clone — trade-offs)
│   ├── Post-clone checklist                                   [TRAP]
│   │   ├── New MAC addresses generated at clone time
│   │   ├── Reset /etc/machine-id (and /var/lib/dbus/machine-id link)
│   │   ├── Set unique hostname + /etc/hosts entries
│   │   ├── Assign static IP via netplan
│   │   ├── Regenerate SSH host keys
│   │   └── Verify product_uuid and MAC uniqueness across all nodes
│   ├── Snapshot strategy
│   │   ├── Named restore points: clean-os · template-ready · pre-kubeadm · cluster-up · pre-upgrade · pre-break
│   │   ├── Snapshot ALL nodes of a cluster together, from a powered-off or consistent state   [TRAP]
│   │   ├── Why reverting ONE node of a running cluster causes drift, cert and etcd problems  [MISSED]
│   │   └── Snapshot sprawl and disk usage
│   └── Automation of the above (awareness): Vagrantfile, cloud-init, Ansible playbook, shell bootstrap scripts   [SE]
│
├── 5. Version Management                                       [VER]
│   ├── Check the CURRENT exam Kubernetes version (from Module 0.1) and install the same minor
│   ├── Install the previous minor too, to practice a real upgrade (N-1 → N)
│   ├── Kubernetes apt repositories are per-minor (pkgs.k8s.io) — selecting/switching minors  [MISSED]
│   ├── Version skew between kubeadm, kubelet, kubectl, and the control plane
│   ├── Pinning (`apt-mark hold`) and unpinning for upgrade labs
│   └── Re-verify version one week before the exam and rebuild practice cluster if the exam moved
│
├── 6. The Primary Cluster: Build Checklist (preview of Module 6.5)
│   ├── Boot three nodes from the template (cp1, w1, w2)
│   ├── Pre-flight checks (ports, swap, runtime, modules, unique IDs)
│   ├── `kubeadm init` with pod CIDR + advertise address chosen to match your network plan
│   ├── kubeconfig copy for the non-root user
│   ├── Install a CNI plugin; wait for nodes Ready
│   ├── `kubeadm join` workers (token + CA cert hash; regenerate if expired)
│   ├── Add metrics-server (lab flags) and a dynamic storage provisioner (local-path)
│   ├── Optional later: add a second control plane + load balancer VM (HA lab, Module 6.8)
│   └── Teardown / rebuild routine (`kubeadm reset`, cleanup of CNI + iptables + kubeconfig, snapshot revert)
│
├── 7. The Disposable Cluster: kind
│   ├── What kind is: Kubernetes nodes as containers, one-command create/delete
│   ├── Install (binary / package), prerequisites, version of node image (`kindest/node:<tag>`)  [VER]
│   ├── `kind create cluster` — name, image, config file
│   ├── Multi-node config (`kind.x-k8s.io/v1alpha4`): control-plane + workers, multiple control planes
│   ├── Config options: port mappings (extraPortMappings), node labels, kubeadmConfigPatches, networking (pod/service CIDR, disableDefaultCNI)
│   ├── Loading local images: `kind load docker-image` / image archive
│   ├── Context naming (`kind-<name>`), `kind get clusters`, `kind get kubeconfig`, `kind export logs`
│   ├── Installing a different CNI on kind (disableDefaultCNI) for NetworkPolicy labs   [CN]
│   ├── Limitations vs exam reality                              [TRAP]
│   │   ├── Nodes are containers (no real systemd-managed kubelet on a VM; different node access)
│   │   ├── kubeadm upgrade, etcd backup/restore and static-pod labs are less realistic
│   │   └── Use kind for speed (workloads, services, RBAC, policies), not for lifecycle labs
│   └── minikube (awareness): drivers, addons, why it is not the primary tool here
│
├── 8. Exam-Style Multi-Cluster Setup                           [EXAM-HOT] [SPEED]
│   ├── Why: every exam task starts with a context switch and may target a different cluster
│   ├── Kubeconfig anatomy: clusters / users / contexts / current-context
│   ├── Merging kubeconfigs (`KUBECONFIG=a:b:c`, `kubectl config view --flatten`)
│   ├── Naming contexts like the exam (short, distinct, easy to mistake)                [TRAP]
│   ├── Practice target: three clusters = kubeadm-A (VMs), kubeadm-B (second small VM set or HA lab), kind-C
│   ├── Context drills: `use-context`, `current-context`, `get-contexts`, `set-context --current --namespace`
│   ├── "Task ritual" practice: paste the context command FIRST, check namespace, then work   [TRAP]
│   ├── Node access drills: `ssh <node>` → `sudo -i` → work → `exit` → confirm you are back on the base host   [TRAP]
│   ├── Working on a node vs working from the base terminal — what runs where (kubectl vs systemctl/crictl/etcdctl)
│   └── Scenario setup scripts: scripts that create the "starting state" of a task and a checker script that grades it   [SE]
│
├── 9. Terminal Setup (your exam cockpit)                        [SPEED]
│   ├── Shell: bash environment, `~/.bashrc` additions, reloading
│   ├── kubectl completion for bash and for the alias `k` (`complete -o default -F __start_kubectl k`)
│   ├── Aliases and variables
│   │   ├── `alias k=kubectl`
│   │   ├── `export do="--dry-run=client -o yaml"`
│   │   ├── `export now="--force --grace-period=0"`
│   │   ├── Namespace/context helpers (optional) and their exam risk (anything you type must be re-creatable in the exam)  [TRAP]
│   │   └── Check what the real exam terminal preconfigures before relying on custom shortcuts   [VER]
│   ├── Editor
│   │   ├── `~/.vimrc` for YAML: expandtab, tabstop=2, shiftwidth=2, autoindent, number
│   │   ├── Paste behavior in vim (`:set paste`) and auto-indent traps
│   │   ├── `KUBE_EDITOR` / `EDITOR` for `kubectl edit`
│   │   └── nano as fallback
│   ├── Terminal multiplexing: tmux basics (split, switch, scroll/copy mode) — or single-terminal discipline
│   ├── Helper tools: jq, yq (if available), watch, column, less, grep/awk basics
│   ├── Copy/paste behavior in the exam remote terminal vs your own (practice in killer.sh)   [TRAP]
│   └── Rebuild-in-60-seconds drill: a single bootstrap snippet that recreates your aliases/vimrc on any fresh terminal
│
├── 10. Practice Platforms & Resources
│   ├── killer.sh exam simulator (2 sessions, 36 h each) — DO NOT burn session 1 early
│   ├── Killercoda (free browser scenarios), KodeKloud labs, other labs — role of each
│   ├── Kubernetes docs as the lab manual: always practice with docs open, only allowed domains   [SPEED]
│   ├── Ready-made question banks vs your own scenario bank (Module 8.3–8.7)
│   └── Timer and scoring habits: stopwatch per task, pass/fail checker per task
│
├── 11. Constraints & Workarounds (work laptop / org network)
│   ├── Proxy / blocked registries / blocked download sites at your organization   [SEC]
│   ├── Image pull problems: Docker Hub rate limits  [MISSED]
│   ├── Pre-pulling and offline images: `crictl pull`, `ctr images import`, `kind load`, registry mirror configuration in containerd
│   ├── Using personal machine/network vs work laptop — policy awareness (do not run labs through corporate security tooling you shouldn't bypass)
│   └── Suspending VMs (save state) to protect battery / laptop thermals / RAM
│
├── 12. Cost & Hygiene Guardrails (cloud labs, if used)
│   ├── Managed cluster awareness (AKS control plane managed, no kubeadm, no static pods on control plane)
│   ├── Per-day cost of running clusters/VMs; budget alerts; auto-shutdown
│   ├── Tear-down habit: delete resource groups / clusters after each session
│   └── Never leave lab clusters running overnight "just in case"
│
├── 13. Baseline Validation (known-good checklist)
│   ├── Nodes Ready, kube-system pods Running, no restarts storm
│   ├── CoreDNS resolves service names from a test pod
│   ├── Pod-to-pod across nodes works (different-node ping/curl)
│   ├── Service ClusterIP + NodePort reachable from host and nodes
│   ├── Dynamic PVC provisions and binds (default StorageClass)
│   ├── `kubectl top nodes/pods` returns data (metrics-server)
│   ├── Certificates valid; clocks aligned across nodes
│   └── Write the checks as a script you can re-run after any rebuild                [SE]
│
└── 14. Module 0.2 Capstone Checkpoint
    ├── Task: Build the template VM; clone cp1, w1, w2; unique IDs verified
    ├── Task: Bootstrap the kubeadm cluster from the clones in under 30 minutes without notes
    ├── Task: Create a 3-node kind cluster from a config file; load a local image into it
    ├── Task: Merge three kubeconfigs and drill context switching with the "task ritual"
    ├── Task: Aliases + vimrc + completion rebuilt from a single snippet on a fresh shell
    └── Task: Run the baseline validation script on both clusters; break one node on purpose and restore it from snapshot
```

---

## 2. Detailed Topic Table (Basic → Intermediate → Advanced)

| # | Topic | Level | Tag | Key Commands / Files |
|---|-------|-------|-----|----------------------|
| 1 | Environment matrix: which lab for which module | Basic | — | decision table |
| 2 | Host resource budget (CPU/RAM/disk) | Basic | [PERF] | `free -h`, `lscpu`, `df -h` |
| 3 | VirtualBox install, virtualization in BIOS, Windows conflicts | Basic | [OS][MISSED] | VirtualBox Manager, `systeminfo` |
| 4 | Ubuntu Server 24.04 minimal install + OpenSSH | Basic | [OS] | installer, `sshd` |
| 5 | NAT vs host-only vs bridged vs NAT Network | Basic/Intermediate | [CN] | VirtualBox network settings |
| 6 | Static IPs with netplan; non-overlapping CIDR plan | Intermediate | [CN][TRAP] | `/etc/netplan/*.yaml`, `netplan apply`, `ip a` |
| 7 | Unique hostname / MAC / product_uuid / machine-id | Intermediate | [OS][MISSED] | `hostnamectl`, `/sys/class/dmi/id/product_uuid`, `/etc/machine-id` |
| 8 | SSH keys, ssh config aliases, passwordless sudo | Basic | [SEC] | `ssh-keygen`, `ssh-copy-id`, `~/.ssh/config`, `visudo` |
| 9 | Time sync across nodes | Intermediate | [SEC][MISSED] | `timedatectl`, `chronyc tracking` |
| 10 | Swap off, kernel modules, sysctls for Kubernetes | Intermediate | [OS][CN] | `swapoff -a`, `/etc/fstab`, `modprobe`, `/etc/modules-load.d/`, `/etc/sysctl.d/` |
| 11 | containerd install + `SystemdCgroup = true` | Intermediate | [OS][TRAP] | `/etc/containerd/config.toml`, `systemctl restart containerd` |
| 12 | crictl configuration | Intermediate | — | `/etc/crictl.yaml`, `crictl ps` |
| 13 | kubeadm/kubelet/kubectl at exam version, pinned | Intermediate | [VER] | `apt-cache madison`, `apt-mark hold` |
| 14 | Template VM + full vs linked clones | Intermediate | — | VirtualBox clone dialog |
| 15 | Post-clone checklist (MAC, machine-id, hostname, SSH host keys) | Intermediate | [TRAP] | `truncate -s 0 /etc/machine-id`, `ssh-keygen -A` |
| 16 | Snapshot strategy and cluster-wide consistency | Intermediate | [MISSED] | VirtualBox snapshots |
| 17 | Build 1 cp + 2 workers with kubeadm | Intermediate | [EXAM-HOT] | `kubeadm init`, `kubeadm join` |
| 18 | CNI install and node readiness | Intermediate | [CN] | `kubectl get nodes -w` |
| 19 | metrics-server + local-path provisioner for labs | Intermediate | — | `kubectl top`, StorageClass |
| 20 | kind install and single-node cluster | Basic | — | `kind create cluster` |
| 21 | kind multi-node config, port mappings, custom CNI | Intermediate | [CN] | `kind.x-k8s.io/v1alpha4` config |
| 22 | kind image loading and log export | Intermediate | — | `kind load docker-image`, `kind export logs` |
| 23 | Kubeconfig merge and context management | Intermediate | [SPEED][TRAP] | `KUBECONFIG`, `kubectl config ...` |
| 24 | SSH-to-node + sudo + return discipline | Intermediate | [TRAP] | `ssh`, `sudo -i`, `exit` |
| 25 | Scenario setup + checker scripts | Advanced | [SE] | bash scripts |
| 26 | Aliases, `$do`, `$now`, completion for `k` | Basic | [SPEED] | `~/.bashrc` |
| 27 | vimrc for YAML, paste traps, KUBE_EDITOR | Basic/Intermediate | [SPEED][TRAP] | `~/.vimrc`, `:set paste` |
| 28 | tmux basics | Intermediate | [SPEED] | `tmux`, prefix keys |
| 29 | Constraints: proxy, registry blocks, rate limits, offline images | Intermediate | [MISSED] | `crictl pull`, `ctr -n k8s.io images import` |
| 30 | Baseline validation script | Advanced | [SE] | bash + kubectl |
| 31 | Rebuild / reset routine | Advanced | [SPEED] | `kubeadm reset`, snapshot revert |
| 32 | Cloud lab cost guardrails | Intermediate | — | budget alerts, teardown |

---

## 3. Concept Deep-Dive Notes (fill in as you learn)

### 3.1 Host and Hypervisor
- [ ] How many VMs can your host run at once without swapping, and what is your maximum cluster layout?
- [ ] What is hardware virtualization (VT-x / AMD-V), and why do conflicting hypervisors (Hyper-V/WSL2) cause trouble? **[OS]**
- [ ] Why do you need two network adapters per VM in this design? **[CN]**

### 3.2 Node Identity and Cloning
- [ ] Why does kubeadm require unique hostname, MAC and product_uuid per node, and what breaks if clones share them? **[OS]**
- [ ] What is `/etc/machine-id`, who consumes it, and why does a cloned VM need a fresh one?
- [ ] What goes in the template, and why must `kubeadm init/join` state stay out of it?

### 3.3 Networking Plan
- [ ] Draw your three address ranges: node network, pod CIDR, service CIDR. Prove they do not overlap. **[CN][TRAP]**
- [ ] Which IP does the API server advertise, and which IP does each kubelet register? What if the NAT adapter's address gets picked? **[CN][TRAP]**
- [ ] Why can't NAT-only adapters be used for node-to-node traffic?

### 3.4 Snapshots and Rebuilds
- [ ] Why is reverting a single node of a running cluster dangerous, and what is the safe way to snapshot a cluster? **[MISSED]**
- [ ] What state survives `kubeadm reset`, and what must you clean manually? **[TRAP]**
- [ ] What is the fastest path from "broken lab" to "known-good lab"?

### 3.5 kind vs kubeadm VMs
- [ ] Which exam skills can you practice faithfully on kind, and which can you not? **[TRAP]**
- [ ] How do you give a kind cluster a different CNI, and why would you? **[CN]**
- [ ] How does `kind load docker-image` avoid a registry pull?

### 3.6 Exam Cockpit
- [ ] Which shortcuts will you actually have in the exam terminal, and which must you be able to recreate in 60 seconds? **[SPEED]**
- [ ] What is the "task ritual," and what goes wrong without it? **[TRAP]**
- [ ] Why do paste and auto-indent corrupt YAML in vim, and what is the fix? **[TRAP]**

### 3.7 Organization Constraints
- [ ] How do you work around blocked registries or rate limits legitimately (mirrors, pre-pulled images, personal network)?
- [ ] What is the cost-hygiene routine for any cloud lab you spin up?

---

## 4. Lab Drills (hands-on, timed)

| # | Drill | Target |
|---|-------|--------|
| 1 | Create a VM from scratch to "template-ready" snapshot, from the checklist | first time: untimed · repeat: < 45 min |
| 2 | Clone 3 nodes, run the post-clone checklist, prove uniqueness (hostname, MAC, product_uuid, machine-id) | < 15 min |
| 3 | `kubeadm init` + CNI + join 2 workers, from bare clones | < 30 min, no notes |
| 4 | Reset the cluster (`kubeadm reset` + cleanup) and rebuild | < 20 min |
| 5 | Revert all nodes to `pre-kubeadm` snapshot and rebuild again | < 15 min |
| 6 | kind: 1 control plane + 2 workers from a config file; load a local image; delete | < 5 min |
| 7 | kind: disable default CNI and install another CNI | < 15 min |
| 8 | Merge 3 kubeconfigs; switch contexts 20 times, confirming the namespace each time | 5 min |
| 9 | "Task ritual" drill: 10 imaginary tasks, each beginning with context switch and namespace check | 10 min |
| 10 | SSH to a node, run `crictl ps`, `systemctl status kubelet`, exit, confirm you are on the base host | 2 min × 5 |
| 11 | Rebuild aliases + vimrc + completion from a single snippet on a fresh shell | < 60 s |
| 12 | Run the baseline validation script and fix everything it flags | until green |
| 13 | Deliberately break a node (stop kubelet, edit a static pod manifest) and restore from snapshot | < 10 min |

---

## 5. Capstone Checklist
- [ ] Host resource budget written down; virtualization confirmed working
- [ ] Template VM built and snapshotted (`template-ready`)
- [ ] Three clones with unique hostname / MAC / product_uuid / machine-id (verified with commands)
- [ ] Static IP plan documented with node, pod and service CIDRs that do not overlap
- [ ] kubeadm cluster up at the **exam version**, all nodes Ready, CoreDNS healthy
- [ ] Previous-minor install path documented for the upgrade lab (Module 6.7)
- [ ] Snapshot set created for all nodes (`pre-kubeadm`, `cluster-up`)
- [ ] 3-node kind cluster created from a config file and deleted cleanly
- [ ] Three kubeconfigs merged; context-switch drill completed
- [ ] Aliases, `$do`, `$now`, completion and vimrc restore from one snippet
- [ ] Baseline validation script written and passing on both clusters
- [ ] Scenario setup/checker script pattern created (one example)
- [ ] Cloud-lab cost guardrails written down (if cloud labs are used)
- [ ] One-paragraph summary, in your own words: "How do I rebuild a known-good Kubernetes practice cluster from nothing, and which environment do I use for which kind of practice?"

---

## 6. Portability Note
This file is self-contained and reusable: paste/upload it into any fresh Claude conversation along with the `/topic-map-teacher` skill and ask Claude to "teach me Module 0.2 from this file, one section at a time" to reproduce this exact curriculum and get consistent teaching regardless of prior chat history. Version-specific items (**[VER]**) must be re-verified against the exam's current Kubernetes version recorded in Module 0.1.
