# Module 0.1 — CKA Exam Blueprint & Competency Map
> Part of: **CKA Mastery Roadmap — Phase 0 (Exam Blueprint & Study System)**
> Learning mode: Orientation → Blueprint → Study System, in one continuous ladder
> Exam target: Certified Kubernetes Administrator (CKA), Kubernetes **v1.37** environment (verified 2026-12-18; re-verify at booking)
> Tags: **[EXAM-HOT]** = high-weight / frequently tested · **[MISSED]** = commonly overlooked leaf topic · **[VER]** = version-sensitive, re-verify · **[TRAP]** = classic point-loser · **[SPEED]** = time-management skill · **[SE]** = Software Engineering practice · **[OS]** = Operating Systems · **[CN]** = Networking · **[SEC]** = Security

---

## 0. How to use this file
This is a **topic map**, not a tutorial. For every leaf node:
1. Learn the concept (official page / docs / handbook).
2. Where it is a hands-on item, do it yourself on a real cluster or VM.
3. Write one line in your own words explaining "why this exists / why it matters for the exam."
4. Check it off.

This module is the **control tower** for the whole roadmap: the competency matrix in Section 4 is the master checklist that every later module reports back to, and Module 8.10 (Gap Audit) re-walks it at the end.

---

## 1. Mindmap Overview

```
MODULE 0.1: CKA EXAM BLUEPRINT & COMPETENCY MAP
│
├── 1. Certification Landscape
│   ├── CNCF / Linux Foundation certification family
│   │   ├── Entry level: KCNA (Kubernetes & Cloud Native Associate), KCSA (Security Associate)
│   │   ├── Practitioner: CKAD (Application Developer), CKA (Administrator)
│   │   ├── Specialist: CKS (Security Specialist) — requires a passing CKA first   [SEC]
│   │   └── Kubestronaut / Golden Kubestronaut programs (awareness)
│   ├── Where CKA sits: audience (DevOps, sysadmin, SRE), difficulty, hands-on only
│   ├── CKA vs CKAD vs CKS — scope differences and overlap
│   ├── Prerequisites: none official (but see recommended prerequisites, Phase 1)
│   └── Why performance-based: what it proves vs a multiple-choice exam
│
├── 2. Exam Facts & Logistics
│   ├── Format
│   │   ├── Online, proctored, performance-based, command-line tasks
│   │   ├── Duration: 2 hours
│   │   ├── Number of tasks (15–20 reported) — confirm in handbook        [VER]
│   │   ├── Passing score (66% reported) — confirm in handbook             [VER]
│   │   └── Partial credit per task — never leave a task blank             [SPEED]
│   ├── Cost & purchase options
│   │   ├── Exam only
│   │   ├── Exam + THRIVE-ONE annual subscription
│   │   ├── Exam + LFS258 course bundle
│   │   ├── Promotions / coupons: how they work, when they expire          [MISSED]
│   │   └── Currency / taxes / regional pricing considerations (India)
│   ├── Entitlements included with registration
│   │   ├── 12-month window to schedule and sit the exam                   [MISSED: clock starts at purchase]
│   │   ├── One free retake
│   │   ├── Two killer.sh simulator sessions (36 hours of access each, from activation)
│   │   └── PDF certificate + digital badge
│   ├── Validity: 2 years · renewal path · CARE program (certification maintenance)
│   ├── Scheduling: choosing date/time, reschedule/cancel policy, timezone traps (IST)   [MISSED]
│   └── Version policy
│       ├── Exam environment aligned to latest K8s minor within ~4–8 weeks of release
│       ├── Current exam version vs the version of your practice cluster   [VER] [TRAP]
│       └── How to check the live version on the LF/CNCF page before booking and again before exam day
│
├── 3. Domains & Weights                                    [EXAM-HOT]
│   ├── Cluster Architecture, Installation & Configuration — 25%
│   ├── Workloads & Scheduling — 15%
│   ├── Services & Networking — 20%
│   ├── Storage — 10%
│   ├── Troubleshooting — 30%   ← heaviest domain; includes the most tasks
│   ├── Weight → study-hours allocation strategy
│   └── Weight → exam time-budget strategy                                   [SPEED]
│
├── 4. The 27 Official Competencies (the master checklist)
│   ├── Cluster Architecture, Installation & Configuration (8)
│   │   ├── C1  Manage role based access control (RBAC)
│   │   ├── C2  Prepare underlying infrastructure for installing a Kubernetes cluster
│   │   ├── C3  Create and manage Kubernetes clusters using kubeadm
│   │   ├── C4  Manage the lifecycle of Kubernetes clusters
│   │   ├── C5  Implement and configure a highly-available control plane
│   │   ├── C6  Use Helm and Kustomize to install cluster components
│   │   ├── C7  Understand extension interfaces (CNI, CSI, CRI, etc.)
│   │   └── C8  Understand CRDs, install and configure operators
│   ├── Workloads & Scheduling (5)
│   │   ├── C9  Understand application deployments and how to perform rolling update and rollbacks
│   │   ├── C10 Use ConfigMaps and Secrets to configure applications
│   │   ├── C11 Configure workload autoscaling
│   │   ├── C12 Understand the primitives used to create robust, self-healing, application deployments
│   │   └── C13 Configure Pod admission and scheduling (limits, node affinity, etc.)
│   ├── Services & Networking (6)
│   │   ├── C14 Understand connectivity between Pods
│   │   ├── C15 Define and enforce Network Policies
│   │   ├── C16 Use ClusterIP, NodePort, LoadBalancer service types and endpoints
│   │   ├── C17 Use the Gateway API to manage Ingress traffic
│   │   ├── C18 Know how to use Ingress controllers and Ingress resources
│   │   └── C19 Understand and use CoreDNS
│   ├── Storage (3)
│   │   ├── C20 Implement storage classes and dynamic volume provisioning
│   │   ├── C21 Configure volume types, access modes and reclaim policies
│   │   └── C22 Manage persistent volumes and persistent volume claims
│   └── Troubleshooting (5)
│       ├── C23 Troubleshoot clusters and nodes
│       ├── C24 Troubleshoot cluster components
│       ├── C25 Monitor cluster and application resource usage
│       ├── C26 Manage and evaluate container output streams
│       └── C27 Troubleshoot services and networking
│
├── 5. Exam Environment & Rules
│   ├── Proctoring (PSI)
│   │   ├── Identity verification: accepted ID, name match with registration       [TRAP]
│   │   ├── Room / desk / webcam / microphone / second-monitor rules
│   │   ├── System check, supported browser, network requirements
│   │   └── Disconnect / interruption handling, proctor chat, breaks
│   ├── Exam interface
│   │   ├── Remote desktop with a single terminal
│   │   ├── Question panel: task text, weight (%), context-switch command, doc links
│   │   ├── Copy/paste shortcuts inside the exam terminal (differ from normal)    [SPEED] [TRAP]
│   │   ├── Flagging and navigating between tasks, notepad
│   │   └── Pre-installed tooling: kubectl, completion, vim/nano, tmux?, jq?, helm?, etcdctl?   [VER]
│   ├── Allowed resources
│   │   ├── Official documentation domains permitted (kubernetes.io/docs and related) [VER]
│   │   ├── Helm docs / Gateway API docs / other allowed sites — confirm in handbook [VER]
│   │   └── What is NOT allowed: personal notes, other tabs, search engines, AI tools
│   ├── Multi-cluster model
│   │   ├── Every task starts with a `kubectl config use-context ...` line
│   │   ├── Tasks run on different clusters and nodes (SSH to a node, return to base)   [TRAP]
│   │   └── Namespace discipline: always check/pass `-n`                                 [TRAP]
│   └── Candidate Handbook, Exam Tips (CKA/CKAD), FAQ — read all three in full
│
├── 6. Official Sources of Truth (bookmark and re-check)
│   ├── LF certification page (domains, price, version, entitlements)
│   ├── CNCF curriculum repo (github.com/cncf/curriculum) — CKA PDF for current version   [VER]
│   ├── Candidate Handbook, Exam Tips, FAQ (docs.linuxfoundation.org)
│   ├── killer.sh simulator (activation, 36-hour window, scoring)
│   ├── kubernetes.io/docs (the only reference you will have in the exam)
│   └── Known discrepancy to re-check: LF page text says v1.37 while its "Curriculum Overview" link label points at a v1.35 PDF   [VER]
│
├── 7. Study System (how the whole roadmap is run)
│   ├── Spaced repetition: review cadence for commands and traps               [SE]
│   ├── Error log: every miss → root cause → drill created
│   ├── Command journal: commands you hesitated on, with the flag you forgot
│   ├── GitHub notes repo structure (phase/module folders, README index, branches)
│   ├── Weekly review ritual and weekly mock/drill quota
│   ├── Time-boxing study sessions; deliberate practice vs passive watching
│   ├── Hands-on-first rule: every concept must end in a terminal, not a video
│   └── Using /topic-map-teacher with each module file (workflow: upload → confirm → teach → Word notes)
│
├── 8. Milestones & Readiness Gates
│   ├── Phase gates: what "done" means per phase (e.g., build a cluster from bare VMs unaided)
│   ├── Self-assessment scoring per competency (0–3 confidence scale)
│   ├── Mock-exam score thresholds that trigger booking                         [SPEED]
│   ├── killer.sh timing: session 1 ≈ 2 weeks before, session 2 ≈ a few days before
│   └── Go / no-go checklist for booking the exam date
│
├── 9. Booking Strategy & Exam-Day Preview
│   ├── When to buy (12-month clock, promotions) vs when to schedule
│   ├── Choosing a slot: personal peak hours, internet stability, Cognizant work calendar
│   ├── Re-verify exam version one week before the exam                         [VER]
│   └── Exam-day ritual preview (full version in Module 8.10)
│
└── 10. Module 0.1 Capstone Checkpoint
    ├── Task: Fill in the competency self-assessment table (Section 4) honestly
    ├── Task: Read the Candidate Handbook + Exam Tips; write 10 rules in your own words
    ├── Task: Set up the GitHub notes repo skeleton for all phases
    └── Task: Pick a target exam window and a weekly hours budget
```

---

## 2. Detailed Topic Table (Basic → Intermediate → Advanced)

| # | Topic | Level | Tag | Where / How to Verify |
|---|-------|-------|-----|-----------------------|
| 1 | CNCF/LF certification family and where CKA fits | Basic | — | LF certification catalog |
| 2 | CKA vs CKAD vs CKS scope differences | Basic | [SEC] | CNCF curriculum repo |
| 3 | Exam format: online, proctored, performance-based | Basic | — | LF CKA page |
| 4 | Duration, task count, passing score | Basic | [VER] | Candidate Handbook |
| 5 | Pricing options and bundles | Basic | — | LF CKA page |
| 6 | Entitlements: 12-month window, retake, 2 simulator sessions | Basic | [MISSED] | LF CKA page |
| 7 | Validity, renewal, CARE program | Basic | — | LF/CNCF CKA pages |
| 8 | Version policy (4–8 weeks after K8s release) | Basic/Intermediate | [VER] | LF CKA page, kubernetes.io releases |
| 9 | Five domains and weights | Basic | [EXAM-HOT] | CNCF curriculum README |
| 10 | Weight → study time allocation | Intermediate | [SPEED] | Section 4 table |
| 11 | The 27 competencies | Basic/Intermediate | [EXAM-HOT] | CNCF curriculum PDF (current version) |
| 12 | Competency → module traceability | Intermediate | — | Section 4 of this file |
| 13 | Proctoring rules, ID, room, system check | Basic | [TRAP] | Candidate Handbook |
| 14 | Exam interface: terminal, question panel, notepad | Intermediate | [SPEED] | Exam Tips, killer.sh |
| 15 | Copy/paste behavior inside the exam terminal | Intermediate | [SPEED][TRAP] | Exam Tips, killer.sh |
| 16 | Allowed documentation domains | Intermediate | [VER] | Candidate Handbook |
| 17 | Multi-cluster contexts and SSH-to-node tasks | Intermediate | [TRAP] | Exam Tips, killer.sh |
| 18 | Namespace and context discipline | Intermediate | [TRAP] | Practice |
| 19 | Error log, command journal, spaced repetition | Intermediate | [SE] | Your own repo |
| 20 | Milestone gates and mock-score thresholds | Advanced | [SPEED] | Module 8.8 |
| 21 | Booking strategy and slot selection | Advanced | — | LF scheduling portal |
| 22 | Exam-version re-verification routine | Advanced | [VER] | LF CKA page |

---

## 3. Concept Deep-Dive Notes (fill in as you learn)

### 3.1 Certification Landscape
- [ ] Why does the CKS require a passing CKA, and what does that imply about CKA's scope? **[SEC]**
- [ ] In one paragraph, what does a performance-based exam verify that a multiple-choice exam cannot?
- [ ] Which of the CNCF exams overlap most with CKA, and which CKA-only topics are not in CKAD?

### 3.2 Format & Logistics
- [ ] What happens to your 12-month eligibility window if you buy early and schedule late?
- [ ] What do the two killer.sh sessions give you, how long is each window, and when should each be used?
- [ ] What is the retake policy, and what should you do between a first attempt and a retake?
- [ ] How and when does the exam's Kubernetes version change, and how do you protect yourself from a version surprise?

### 3.3 Domains, Weights and Time Budget
- [ ] Which domain carries the most weight, and why does that change *how* you study (not just how long)?
- [ ] If an exam has ~17 tasks over 120 minutes, what is your average minutes-per-task, and how do task weights change your triage order?
- [ ] Why is partial credit important to your strategy?

### 3.4 Exam Environment
- [ ] What must you do at the very start of *every* task before touching anything? **[TRAP]**
- [ ] How do you move between a task's cluster, a node over SSH, and back without losing context? **[TRAP]**
- [ ] Which documentation sites are allowed, and how will you navigate them fast? **[SPEED]**
- [ ] How do copy/paste shortcuts in the exam terminal differ from your normal terminal? **[SPEED]**

### 3.5 Study System
- [ ] What goes into the error log, and how does an entry turn into a drill?
- [ ] What is your weekly cadence for review, drills, and mocks?
- [ ] How will you keep notes in GitHub so they are searchable and exam-useful (without bringing them into the exam)?

---

## 4. Competency Traceability Matrix (the master checklist)

> **Rule: no competency is "covered" until its confidence reaches 3 (can do it unaided under time pressure).**
> Confidence scale: 0 = never seen · 1 = understand, can't do unaided · 2 = can do with docs · 3 = can do fast, unaided, and fix it when broken.

### 4.1 Cluster Architecture, Installation & Configuration — 25%

| ID | Official competency | Primary module(s) | Supporting module(s) | Conf. 0–3 |
|----|---------------------|-------------------|----------------------|-----------|
| C1 | Manage role based access control (RBAC) | M6.1, M6.2 | M2.3, M7.8 | [ ] |
| C2 | Prepare underlying infrastructure for installing a Kubernetes cluster | M6.4 | M1.1, M1.2, M1.6 | [ ] |
| C3 | Create and manage Kubernetes clusters using kubeadm | M6.5, M6.6 | M2.1, M2.3 | [ ] |
| C4 | Manage the lifecycle of Kubernetes clusters | M6.7 | M6.6, M7.5, M7.6 | [ ] |
| C5 | Implement and configure a highly-available control plane | M6.8 | M1.2 (L4/LB), M6.7 | [ ] |
| C6 | Use Helm and Kustomize to install cluster components | M3.10, M3.11, M6.10 | M4.5, M4.6 | [ ] |
| C7 | Understand extension interfaces (CNI, CSI, CRI, etc.) | M6.9 | M1.4 (CRI), M4.1 (CNI), M5.4 (CSI) | [ ] |
| C8 | Understand CRDs, install and configure operators | M6.9 | M3.10, M6.10 | [ ] |

### 4.2 Workloads & Scheduling — 15%

| ID | Official competency | Primary module(s) | Supporting module(s) | Conf. 0–3 |
|----|---------------------|-------------------|----------------------|-----------|
| C9 | Understand application deployments and how to perform rolling update and rollbacks | M3.5 | M2.3, M3.6 | [ ] |
| C10 | Use ConfigMaps and Secrets to configure applications | M3.2 | M3.1, M6.3 (encryption at rest) | [ ] |
| C11 | Configure workload autoscaling | M3.9 | M3.3 (requests), M7.3 (metrics-server) | [ ] |
| C12 | Understand the primitives used to create robust, self-healing, application deployments | M3.4, M3.5, M3.6, M3.7 | M3.9 (PDB) | [ ] |
| C13 | Configure Pod admission and scheduling (limits, node affinity, etc.) | M3.3, M3.8 | M6.3 (admission, PSA) | [ ] |

### 4.3 Services & Networking — 20%

| ID | Official competency | Primary module(s) | Supporting module(s) | Conf. 0–3 |
|----|---------------------|-------------------|----------------------|-----------|
| C14 | Understand connectivity between Pods | M4.1 | M1.2, M4.3 | [ ] |
| C15 | Define and enforce Network Policies | M4.7 | M4.1 (CNI enforcement), M7.7 | [ ] |
| C16 | Use ClusterIP, NodePort, LoadBalancer service types and endpoints | M4.2, M4.3 | M7.7 | [ ] |
| C17 | Use the Gateway API to manage Ingress traffic | M4.6 | M3.10, M7.7 | [ ] |
| C18 | Know how to use Ingress controllers and Ingress resources | M4.5 | M4.6 (migration), M7.7 | [ ] |
| C19 | Understand and use CoreDNS | M4.4 | M1.2 (DNS), M7.7 | [ ] |

### 4.4 Storage — 10%

| ID | Official competency | Primary module(s) | Supporting module(s) | Conf. 0–3 |
|----|---------------------|-------------------|----------------------|-----------|
| C20 | Implement storage classes and dynamic volume provisioning | M5.3 | M5.4, M6.10 | [ ] |
| C21 | Configure volume types, access modes and reclaim policies | M5.1, M5.2 | M3.6 (StatefulSet) | [ ] |
| C22 | Manage persistent volumes and persistent volume claims | M5.2 | M5.3, M7.8 | [ ] |

### 4.5 Troubleshooting — 30%

| ID | Official competency | Primary module(s) | Supporting module(s) | Conf. 0–3 |
|----|---------------------|-------------------|----------------------|-----------|
| C23 | Troubleshoot clusters and nodes | M7.5 | M6.6, M6.7, M7.1 | [ ] |
| C24 | Troubleshoot cluster components | M7.6 | M6.6, M6.5 | [ ] |
| C25 | Monitor cluster and application resource usage | M7.3 | M3.3, M3.9 | [ ] |
| C26 | Manage and evaluate container output streams | M7.2 | M1.4 (crictl), M2.3 | [ ] |
| C27 | Troubleshoot services and networking | M7.7 | M4.x, M7.4 | [ ] |

### 4.6 Cross-cutting modules (not tied to one competency, but required for all)

| Module | Why it exists | Feeds competencies |
|--------|---------------|--------------------|
| M0.2 Lab environment | You cannot practice without clusters | All |
| M1.x Prerequisites | Linux, networking, TLS, containers, YAML | C2, C5, C14, C23–C27 |
| M2.1–M2.3 Core foundations, API, kubectl | Everything is kubectl + API objects | All |
| M7.1, M7.4, M7.8, M7.9 Troubleshooting method and gauntlet | 30% of the exam is diagnosing, not building | C23–C27 and every other domain |
| M8.1–M8.10 Exam mastery | Speed, mocks, scenarios, gap audit | All |

---

## 5. Domain Weight → Study & Exam Time Planning

| Domain | Weight | Rough share of study hours (guideline) | Rough exam-minute budget (120 min) |
|--------|--------|----------------------------------------|------------------------------------|
| Troubleshooting | 30% | 30% + break-and-fix labs in every phase | ~36 min |
| Cluster Architecture, Installation & Configuration | 25% | 25% | ~30 min |
| Services & Networking | 20% | 20% | ~24 min |
| Workloads & Scheduling | 15% | 15% | ~18 min |
| Storage | 10% | 10% | ~12 min |

> These are planning guidelines derived from the weights, not official numbers. Adjust study hours upward for domains where your Section 4 confidence is lowest.

---

## 6. Verified Facts Snapshot (checked 2026-12-18 — re-verify before booking)

| Item | Value | Source quality |
|------|-------|----------------|
| Exam type | Online, proctored, performance-based, command line | LF CKA page |
| Duration | 2 hours | LF CKA page |
| Exam environment version | Kubernetes v1.37 | LF CKA page |
| Version policy | Aligned to latest K8s minor within ~4–8 weeks of release | LF CKA page |
| Domains / weights | 25 / 15 / 20 / 10 / 30 | LF CKA page + CNCF curriculum README |
| Competencies | 27 (8 + 5 + 6 + 3 + 5) | LF CKA page |
| Price (USD) | Exam only $445 · with THRIVE-ONE $625 · with LFS258 $645 | LF CKA page (check current promotions) |
| Entitlements | 12-month eligibility · one retake · two killer.sh simulations (36 h each from activation) | LF CKA page |
| Validity | 2 years | LF CKA page |
| Prerequisites | None | LF CKA page |
| Passing score | 66% | Secondary source — confirm in Candidate Handbook |
| Number of tasks | 15–20 | Secondary source — confirm in Candidate Handbook |
| Next K8s release | 1.38 reported as planned for 2026-12-16, so the exam version may move in early 2027 | Secondary source — verify on kubernetes.io |
| Doc-link mismatch | LF page text says v1.37, but its "Curriculum Overview" link label points to a v1.35 PDF; the CNCF repo lists a v1.37 PDF | LF page vs CNCF repo — use the repo's current PDF |

---

## 7. Capstone Checklist
- [ ] Read the Candidate Handbook and Exam Tips in full; wrote 10 exam rules in my own words
- [ ] Downloaded the current CNCF CKA curriculum PDF and confirmed all 27 competencies match Section 4
- [ ] Filled in the confidence column for all 27 competencies (honest baseline)
- [ ] Created the GitHub notes repo skeleton (one folder per phase, one file per module, README index)
- [ ] Created the error log and command journal files
- [ ] Chose a target exam window and a weekly hours budget
- [ ] Re-checked the live exam Kubernetes version and noted it in my repo
- [ ] One-paragraph summary, in my own words: "What does the CKA test, how is it scored and timed, and what is my plan to prove each of the 27 competencies?"

---

## 8. Portability Note
This file is self-contained and reusable: paste/upload it into any fresh Claude conversation along with the `/topic-map-teacher` skill and ask Claude to "teach me Module 0.1 from this file, one section at a time" to reproduce this exact curriculum and get consistent teaching regardless of prior chat history. Module IDs referenced in Section 4 (M1.x … M8.x) refer to the CKA Mastery Roadmap plan; each is delivered as its own file.
