
<p align="center">
<img src="https://github.com/user-attachments/assets/a61cb88e-ab84-472d-a053-cd641310ab41", width="300", height="300">
</p>

<h1 align="center"> PROC-HACKER </h1>

<p align="center">
  <b>Linux based process analyzer for hackers.</b><br>
</p>

### DESCRIPTION
Proc Hacker is a local-first incident-response workbench for Linux. It ranks suspicious processes, maps their lineage, follows the files and sockets they touch, detonates a target in an isolated Sniper session, and preserves evidence you can review later.

---

## Contents

- [Quick start](#quick-start)
- [What it does](#what-it-does)
- [Requirements](#requirements)
- [The views](#the-views)
- [How triage works](#how-triage-works)
- [Root vs. unprivileged](#root-vs-unprivileged)
- [Files, evidence and data](#files-evidence-and-data)
- [Privacy and network behaviour](#privacy-and-network-behaviour)
- [Safety and authorized use](#safety-and-authorized-use)
- [Inside the single ELF](#inside-the-single-elf)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)

---

## Quick start

Download the `proc-hacker` ELF, then:

```bash
chmod +x proc-hacker
./proc-hacker
```

That opens the dashboard in a native desktop window. The unprivileged session observes and records without elevated host access: process inventory, indicators, triage, network visibility within your permissions, watchers and evidence capture.

For the full feature set - eBPF file tracking and the global Live feed, the complete socket table, passive DNS/TLS capture and privileged actions - launch it as root from the same graphical session:

```bash
sudo ./proc-hacker
```

The shipped binary is built for **Linux x86-64**. It is not a Windows or macOS executable.

### First run

No configuration is required. On first launch Proc Hacker creates its evidence and capture directories, starts the local dashboard server, and opens the window. There is no account, cloud sign-in, or setup wizard.

---

## What it does

Proc Hacker keeps the context of a live incident in one place:

| Area | What you get |
| --- | --- |
| Host posture | Process count, flagged processes, risk queue, external sockets, watchers, recordings and evidence totals |
| Ranked triage | Scored cases, severity, ATT&CK mapping, recommendations, process births and new binaries |
| Process map | Live process tree with parent/child lineage, users, CPU, memory, indicators and filters |
| Process detail | Command line, executable hash, working directory, provenance, systemd unit, login, open files, sockets, children and safety checks |
| File activity | Root-enabled eBPF tracking of a single process's creates and writes; path watchers with hashes and artifact copies |
| Sniper | Launch a binary, ELF or Python script in an isolated bubblewrap/unshare sandbox, or deliberately on the host, and record its output, children, sockets, DNS/TLS names, files, drops, resources and captures |
| Persistence | Capture baselines and checkpoints of cron, systemd, boot, shell, autostart, SSH and loader artifacts, then diff what appeared, vanished or changed |
| Live feed | System-wide eBPF events for exec, file writes, connect, memfd and ptrace, plus passive DNS, TLS SNI and HTTP Host capture |
| Network | Listening and external sockets with owning process, remote endpoint, scope and optional IP intelligence |
| Evidence | JSON and TXT reports, captured artifacts with source metadata, preview, download and deletion |
| System scan | Read-only checks for loader hijacks, persistence, SSH abuse, temporary executables, live process indicators and ClamAV matches |
| Hash check | Match a SHA-256 or local file against the bundled known-malware database |

Proc Hacker is not an EDR replacement or a malware-analysis hypervisor. Its isolated Sniper profile uses bubblewrap or unshare for disposable temp trees, private namespaces, resource limits and network isolation, but it is not a hardened VM. It observes and records; you decide what to do with the result.

---

## Requirements

Install the GUI runtime on Debian/Ubuntu:

```bash
sudo apt update
sudo apt install libgtk-3-0 gir1.2-webkit2-4.1
```

Fedora:

```bash
sudo dnf install gtk3 webkit2gtk4.1
```

If the window does not open, see [Troubleshooting](#troubleshooting).

### Optional host tools

These are not required to run Proc Hacker, but they enable extra capability:

| Tool | Enables | Install |
| --- | --- | --- |
| `bwrap` / `unshare` | Isolated Sniper detonation: disposable filesystem, private namespaces, no network by default and collected drops | `sudo apt install bubblewrap` (util-linux provides `unshare`) |
| `bcc` / eBPF | Per-process `openat` file tracking and the system-wide Live feed (root only) | `sudo apt install bpfcc-tools libbpfcc-dev python3-bpfcc` |
| `clamscan` | Local ClamAV signature matching during a system scan | `sudo apt install clamav && sudo freshclam` |
| `systemctl` | Systemd unit provenance and guarded service/binary removal | Provided by systemd |

eBPF support depends on the host kernel, kernel headers, and bcc build. The ELF does not embed `bcc`; install the host runtime on Debian/Ubuntu before launching Proc Hacker as root:

```bash
sudo apt update
sudo apt install bpfcc-tools libbpfcc-dev python3-bpfcc
```

It commonly works on a normal desktop/server kernel and is commonly unavailable inside restricted containers.

The isolated Sniper profile needs user namespaces and either `bwrap` (recommended) or `unshare`. On Debian/Ubuntu:

```bash
sudo apt install bubblewrap
```

If neither tool is available, Sniper falls back to the Host profile. Host detonation runs the target directly on the machine.

---

## The views

### Dashboard

The landing view summarizes the host:

- process, flagged, risk-queue, external-link, tracker, watcher and evidence counters;
- the detection priority queue with the top cases;
- flagged processes and their indicators;
- an activity feed for file tracking, watchers, recordings and hash checks.

Use it to decide where to look first, then pivot into Triage or Map.

### Triage

Triage is the ranked case queue. Each case carries:

- a severity and score;
- the signals that fired, with details;
- ATT&CK technique mapping;
- a recommended next action;
- process context and parent lineage.

Controls:

- filter cases by **Open**, **Active**, **Acknowledged** or **All**;
- filter by severity;
- acknowledge or reopen cases individually or in bulk;
- inspect **Process births**, which records new processes even when they exit between inventory samples;
- see new binaries and new high-risk activity as the live system changes.

The first snapshot establishes a baseline. Processes that appear later are recorded as births. Cases remain available after a process exits so short-lived activity is not silently lost.

### Map

The Map view is the live process tree.

- Filter by name, PID, user, executable or command line.
- Use the **All**, **Flagged**, **Network** and **Root** chips to narrow the tree.
- Expand or collapse branches.
- Select a process to inspect:
  - command line, executable path, working directory and hash;
  - user, groups, login, systemd unit and binary ownership;
  - launch chain and parent process;
  - indicators with severity and explanation;
  - open files and sockets;
  - child processes;
  - safety and purge eligibility.

Actions available from the detail pane:

| Action | What it does |
| --- | --- |
| **Track created files** | Starts eBPF tracking for that PID when `bcc` and root are available; created files can be copied into `captured_files/` |
| **Record evidence** | Samples the process at 0.5 s, 1 s, 2 s or 5 s and writes a JSON/TXT recording when stopped |
| **Terminate** | Sends a normal termination signal after safety checks |
| **Force kill** | Sends `SIGKILL` after safety checks |
| **Remove service + binary** | Guarded destructive action for an unambiguous, admin-managed systemd service and its executable |

Proc Hacker refuses to signal PID 1, itself, or its own ancestors. An unprivileged instance can signal only processes owned by the same user. Purge additionally refuses package-managed units, user-manager units, templates, scopes, slices and paths that do not match the unit's own executable.

### Sniper

Sniper is a controlled behavior session for one target at a time.

1. Choose an ELF, executable or `.py` script.
2. Optionally set arguments, working directory and sample interval.
3. Choose an **Isolated** or **Host** detonation profile.
4. Choose **User** or **Root** execution (root requires a root Proc Hacker session).
5. Leave **Share network** off for isolation, or enable it when the target needs the network.
6. Set the timeout, memory and file-size limits (defaults: 60 s, 512 MiB and 128 MiB).
7. Enable or disable copying created files.
8. Start the session.

Target stdin stays open for the whole session. Scripts that call `input()` or read from stdin wait for a line instead of failing with `EOFError`; type the answer in the **stdin** row under **Target output** and press Enter. Each sent line is echoed in the behavior timeline. Python targets run with `-u`, so prompts and output appear immediately rather than staying in the interpreter's buffer.

Limits accept up to 900 s timeout, 8 GiB memory and 2 GiB file size; out-of-range values are clamped by the backend. The same limits apply to both profiles.

The two profiles change the isolation, not the telemetry:

| Property | Isolated | Host |
| --- | --- | --- |
| Default | Yes, when `bwrap` or `unshare` is available | Fallback when neither is available |
| Host filesystem | Read-only with bubblewrap; `unshare` replaces the temp trees but keeps normal permissions elsewhere | Read-write with your permissions |
| Working directory | `/tmp/work` | The directory you enter |
| Home | `/tmp/home` | The real home or selected identity |
| Network | Private; off unless **Share network** is enabled | Host network |
| Namespaces | Private PID, mount, IPC, UTS and network | Host |
| Privileges | Bubblewrap drops capabilities; `unshare` runs as the selected identity | Selected identity; root targets are root |
| Limits | Hard timeout plus CPU, memory and file-size rlimits | The same timeout and rlimits |
| Drops | Collected from the sandbox before cleanup | Not collected |
| Use for | Untrusted or unknown samples | Samples you trust, or a host without a sandbox tool |

**Isolated profile** (the default when bubblewrap or unshare is available):

- with bubblewrap, the host filesystem is mounted read-only; `/tmp`, `/var/tmp`, `/dev/shm` and `/run` are replaced with disposable directories. With `unshare`, those temp trees are replaced but the rest of the host filesystem keeps its normal permissions;
- the target runs from `/tmp/work` with a fresh home at `/tmp/home`, regardless of the working directory entered above;
- the target must be readable inside the sandbox, and files under the replaced temp trees are not visible there;
- the target gets private PID, mount, IPC, UTS and network namespaces and has no network unless **Share network** is enabled;
- the session is bounded by a hard timeout plus CPU, memory and file-size rlimits, and bubblewrap drops capabilities;
- files left in the sandbox's temporary trees are collected as drops when the session ends and can be copied into `captured_files/`;
- root targets keep the host user namespace and only `CAP_DAC_OVERRIDE`, so root can still reach targets and data under a user-owned home directory while the other namespaces stay private;
- the sandbox is removed after the evidence report is saved.

The isolated profile is not a virtual machine or a security boundary. It shares the host kernel and does not contain a kernel exploit or a deliberate escape. Use a disposable VM for real malware.

**Host profile** runs the target directly on the machine with host networking. Use it only for samples you trust.

While the target runs, Sniper follows:

- stdout and stderr;
- snapshots of resources: CPU, RSS, threads and process state;
- child processes;
- sockets and external endpoints;
- DNS queries, TLS SNI and HTTP Host names when Proc Hacker runs as root (or has `CAP_NET_RAW`) and the target has network access;
- files created, modified or opened, with capture when possible;
- sandbox drops collected when an isolated session ends;
- behavior events, including launch and exit details.

When the session ends, Proc Hacker writes a JSON and TXT evidence report. The target is hashed and copied (up to 32 MiB) when capture is enabled. A finished session remains inspectable until a new target is launched.

**Root targets inherit root privileges.** Use **User** whenever possible, and only Sniper code you are prepared to execute. A disposable VM is the right place for real malware.

### Persistence

The Persistence view tracks the artifacts an attacker is most likely to modify to survive a reboot or a login.

- **Capture baseline** records the current state and makes it the reference snapshot.
- **Capture checkpoint** records another point-in-time snapshot without replacing the baseline.
- **Compare now** rescans and diffs the current state against the selected baseline.

Snapshots cover:

- cron, anacron, at and related spool jobs;
- systemd system and user units, plus drop-ins;
- boot scripts and `rc.local`;
- system and per-user shell profiles;
- XDG autostart entries;
- SSH `authorized_keys` files;
- dynamic-loader configuration.

Each entry records category, path, size, permissions, owner, group, mtime, symlink target, SHA-256 and readable lines. The diff reports added, removed and modified artifacts. Modified files include added and removed line previews. Up to 40 snapshots are retained, and snapshots can be deleted individually.

Snapshots are read-only and permission-bound. The view is not a continuous file-integrity monitor: it compares points in time that you request, and it only scans the paths listed above.

### Live feed

The Live feed combines two local telemetry sources.

**Global eBPF feed** (root and `bcc` required):

- `execve` process launches;
- `openat` file creations and writes;
- `connect` calls with the remote endpoint;
- `memfd_create` memory-backed executables;
- `ptrace` attach and injection requests.

**Passive DNS / TLS capture** (root or `CAP_NET_RAW` required):

- DNS queries and query types;
- TLS SNI names on TLS ports;
- HTTP Host headers on port 80.

Filter the feed by process, PID, path, domain or event kind, and use the All, Exec, Files, Connect, Memfd, Ptrace and DNS/TLS chips to narrow it. Each source can be started, stopped and cleared independently.

The feed is live operational telemetry. It is bounded in memory, is not a packet capture, and the feed itself is not written to evidence. DNS/TLS capture records names and endpoints, not payloads.

### Files

The Files view manages integrity monitoring and captured artifacts.

- Add a file or directory watcher.
- Choose recursive or non-recursive scanning.
- Watchers poll for changes about once per second and report created, modified and deleted files.
- Changed files can be copied into `captured_files/` with an `.info` sidecar recording the source, path, hashes and metadata.
- Browse captured artifacts, preview text or images, inspect a hex dump, download the raw file, or delete entries.

Watchers are permission-bound: an unprivileged session can read only what the current user can read.

### Network

The Network view lists TCP/UDP sockets with:

- owning process and PID;
- local and remote endpoints;
- connection state;
- scope - loopback, private, or external;
- total, external and listening counts.

Filter by process, PID, address or state. Select a remote address to open IP intelligence:

- address family and scope;
- reverse DNS;
- live socket usage;
- for public addresses, optional enrichment from `ipwho.is` when you explicitly request it.

Passive DNS queries and TLS SNI names are not socket rows. They appear in the Live feed and in Sniper evidence when capture is running.

### Evidence

Evidence lists the JSON/TXT recordings produced by process recordings and Sniper sessions. Open a report to inspect:

- recording start and end;
- snapshot count;
- process identity and resources;
- tracked files and captures;
- final sockets and child processes;
- behavior events and target output for Sniper sessions;
- the sandbox profile, backend, network mode and resource limits for isolated sessions;
- DNS/TLS names, sandbox drops and the target copy for Sniper sessions.

Reports can be downloaded or deleted. The JSON format is designed to remain readable by older evidence files, and TXT is generated for human review.

### Scan

The Scan view runs a read-only heuristic malware scan. It does not modify the host.

| Check | What it inspects |
| --- | --- |
| Loader hijack | `/etc/ld.so.preload`, loader configuration files and temporary or home paths in the loader search path |
| Scheduled tasks | cron, anacron, at and related spool files |
| Boot services | systemd units, init scripts and `rc.local` |
| Shell startup | system-wide profiles and per-user shell startup files |
| Desktop autostart | XDG `.desktop` autostart entries |
| SSH access | `authorized_keys` permissions, symlinks, forced commands and `LD_PRELOAD` injection |
| Temporary executables | ELF binaries, scripts, SUID/SGID files and hidden executables in `/tmp`, `/var/tmp`, `/dev/shm` and `/run/shm` |
| Live processes | Indicators already derived from the live process inventory |
| ClamAV signatures | Optional local `clamscan` pass over high-risk candidates |

Findings are sorted by severity and can be filtered by Critical, High, Medium or Low. The scan can be cancelled. ClamAV matching is optional and may add significant time depending on the number and size of candidates.

### Hash

The Hash view accepts either:

- a 64-character SHA-256 hash; or
- a readable local file path.

Local files are hashed and compared with the bundled known-malware database. The database currently contains about **799,000** unique SHA-256 values. Everything is local; the hash view does not upload the file or the digest.

### Settings

The Settings dialog contains appearance controls only:

- font size scaling;
- overall zoom;
- dark or light theme;
- interface style: Flat, Material, Terminal, or Minimalism.

---

## How triage works

Every inventory snapshot is evaluated against process indicators and command-line/lineage rules. Each signal contributes a score; the total is capped at 100. Severity is then determined from both the score and the highest-severity signal:

- **Critical** - a critical signal is present, or the score is 75+.
- **High** - a high signal is present, or the score is 45+.
- **Medium** - a medium signal is present, or the score is 18+.
- **Low** - everything else.

A case is retained when it is at least medium severity and meets the minimum score threshold. Scores are triage hints, not proof.

### Command and lineage rules

| Severity | Rule | Typical trigger | ATT&CK |
| --- | --- | --- | --- |
| Critical | Web service spawned a shell | `nginx`, `apache2`, `php-fpm`, `gunicorn`, `node`, `java` or a similar service spawns `sh`, `bash` or an interpreter | T1059.004, T1190 |
| Critical | Downloads and executes remote code | `curl`, `wget` or `fetch` piped into a shell | T1105, T1059.004 |
| Critical | Reverse-shell command | `/dev/tcp`, `nc -e`, `socat ... exec:` and similar patterns | T1059.004, T1071.001 |
| Critical | Fileless executable from memory | Executable is backed by a `memfd:` object | T1620 |
| High | Desktop app spawned a shell | Browser, mail client, office suite or file manager launches a shell or interpreter | T1204.002, T1059.004 |
| High | Crypto-mining tool | Miner names or mining-pool protocols such as `xmrig`, `minerd`, `stratum+tcp` | T1496 |
| High | Shell with an external socket | A shell owns a socket leaving the local network range | T1059.004, T1071.001 |
| High | `LD_PRELOAD` injection | Command line sets `LD_PRELOAD=` | T1574.006 |
| High | Scripted network access | Interpreter one-liner uses socket, subprocess or pty primitives | T1059.006, T1071.001 |
| High | Hidden executable | Executable filename starts with a dot | T1036.005 |
| Medium | Decodes an encoded payload | `base64 -d`, `xxd -r`, `openssl enc -d`, `uudecode` | T1027, T1140 |
| Medium | Network tool with an external socket | `nc`, `ncat`, `socat` or similar with a public peer | T1071.001 |

### Process indicators

Indicators add context even when no command-line rule fires:

- **High**: deleted executable, execution from a temporary directory, root process running a binary from a user-writable path.
- **Medium**: missing executable path, process name that does not match its binary, readable command line without a resolvable executable.
- **Medium/Low**: external network connections, with root-owned processes weighted higher.
- **Low**: high CPU use or a large resident memory footprint.

Kernel threads and Proc Hacker's own process tree are excluded from triage to avoid self-noise.

### System-scan line rules

The malware scanner also matches command patterns in startup files, services and live process command lines:

- download-and-execute;
- reverse-shell patterns;
- execution or reference to files in temporary directories;
- encoded payload decoding;
- scripted network or shell access;
- `LD_PRELOAD` outside the loader configuration;
- shell history tampering.

These findings are read-only heuristics. A legitimate build script, container entrypoint or package hook can match several of them.

---

## Root vs. unprivileged

Proc Hacker is designed to open and remain useful without root. Root unlocks visibility and destructive actions.

| Capability | Unprivileged | Root |
| --- | --- | --- |
| Process inventory and triage | Yes, within visibility | Full host view |
| Process map and provenance | Yes, within `/proc` permissions | Full |
| Socket table | Partial; other users' sockets may be hidden | Full |
| eBPF per-process file tracking | No | Yes, when `bcc` is available |
| Global eBPF Live feed | No | Yes, when `bcc` is available |
| Persistence snapshots and diffs | Yes, within file permissions | Host-wide where readable |
| Path watchers and artifact capture | Where the user can read | Host-wide where readable |
| Record evidence | Yes | Yes |
| Isolated Sniper detonation | Yes, when `bwrap`/`unshare` and user namespaces are available | Yes |
| Sniper as current user | Yes | Yes |
| Sniper as root | No | Yes |
| Passive DNS / TLS SNI / HTTP Host capture | No, unless the process has `CAP_NET_RAW` | Yes |
| Terminate / force kill | Own processes only | Any process except protected ones |
| Remove service + binary | Normally blocked | Allowed only when the safety plan validates |
| System scan depth | Limited by file permissions | Deeper coverage |
| ClamAV scan | Yes, if installed | Yes, if installed |

Root does not make the tool omniscient. Kernel threads, unreadable `/proc` entries, restricted containers, missing bcc support and missing systemd metadata all degrade gracefully instead of failing the dashboard.

---

## Files, evidence and data

JSON reports can include:

- process identifier;
- recording start and end;
- per-snapshot process state, sockets, open files and tracked files;
- tracked-file summary;
- Sniper target metadata, command, run-as identity, output, final connections, final children and captures;
- Sniper sandbox profile, backend, network mode, resource limits and drop count;
- passive DNS queries, TLS SNI names and HTTP Host entries seen during a Sniper session;
- behavior events and target output.

### Captured artifacts

Captured files are flat copies with a readable name and a `.info` sidecar. The sidecar records:

- original path;
- size and SHA-256 of the preserved copy;
- permissions and ownership;
- created, modified and accessed timestamps;
- capture source: process, session, PID, user, role or watched path.

Captures are intended for small artifacts. The default capture limit is 8 MiB per file, with a 32 MiB limit for the Sniper target copy. Large files are skipped and the reason is recorded.

Isolated Sniper sessions collect files left in the sandbox and record them as drops. When capture is enabled, drops are copied with role `drop` before the sandbox is removed.

### Hash database

The known-malware database is embedded directly in the binary. There is nothing to download or configure separately, and updated databases arrive with a newer binary.

---

## Privacy and network behaviour

Proc Hacker is local by design.

- The dashboard server binds only to `127.0.0.1` on an ephemeral port.
- The native window loads that loopback server; there is no LAN listener.
- No accounts, telemetry, cloud sync or background upload.
- ClamAV scanning and hash checks happen locally.
- Reverse DNS uses the system resolver.
- Passive DNS, TLS SNI and HTTP Host capture runs locally with `CAP_NET_RAW`. While only names and endpoints are recorded, they stay in memory and in Sniper evidence unless you delete the report.
- Isolated Sniper detonation has no network by default. If you enable **Share network**, the target's traffic uses the host network stack like any other process.
- Public-IP enrichment is the only third-party request: when you open an IP detail panel for a public address, the address can be sent to `ipwho.is` for ASN/country/ISP data. The result is cached for about six hours. Private, loopback and link-local addresses are not sent. The IP modal says when the address was sent to that service.
- There is no auto-update. Download a newer ELF manually when one is published.

Captured files and evidence can contain sensitive host data. Treat the evidence directory with the same care as any other incident artifact.

---

## Safety and authorized use

Proc Hacker can terminate processes, remove a systemd service and delete its executable, and execute arbitrary targets in Sniper. Those actions are real.

- Use Proc Hacker only on systems you own or are explicitly authorized to inspect.
- Review the command line, parent, user and indicators before terminating anything.
- Prefer **Terminate** over **Force kill** when a graceful signal is enough.
- **Remove service + binary** is intentionally conservative. If the button is blocked, do not work around the guard blindly; investigate the unit and ownership manually.
- Sniper runs the target with the selected identity. **Root targets are root code.**
- The isolated Sniper profile reduces host exposure but is not a security boundary. It shares the host kernel, and a kernel or bubblewrap escape is outside its threat model. Use a disposable VM for real malware.
- Isolated Sniper has no network by default. Enabling **Share network** gives the target the host network path, so review the target before you enable it.
- Running Proc Hacker as root gives the application root authority over the host. Run only the binary you trust, and verify its checksum if one is published.

Proc Hacker is not a substitute for a full EDR, a forensic acquisition tool, or a hardened malware sandbox.

---

## Inside the single ELF

Proc Hacker is distributed as a Nuitka onefile Linux x86-64 binary. It embeds the Python runtime, the `proc_hacker` modules, the dashboard assets and the SHA-256 database, so the host does not need Python or pip. The runtime is unpacked to a temporary directory when the binary starts.

Evidence, captures, persistence snapshots and sandbox directories are written under `${XDG_DATA_HOME:-~/.local/share}/proc-hacker/`. The compiled build does not write incident data next to the ELF.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `no graphical session (DISPLAY/WAYLAND_DISPLAY is not set)` | Running from SSH, a service, or a bare TTY | Launch from a terminal inside the desktop session |
| `no pywebview GUI backend is available` | GTK/WebKit or PyGObject missing | Install `libgtk-3-0 gir1.2-webkit2-4.1` on Debian/Ubuntu, or the equivalent on your distro |
| Window does not appear under `sudo` | Root lost the desktop environment | Launch from the graphical session, or run the root command in a shell that has the display variables set |
| `eBPF file tracking needs bcc and root` | bcc missing or not root | Install `bcc` and launch Proc Hacker as root; check kernel support |
| `Isolated detonation needs bubblewrap (bwrap) or util-linux unshare` | Neither sandbox tool is installed, or user namespaces are disabled | Install `bubblewrap`, enable unprivileged user namespaces, or deliberately use the Host profile for a trusted sample |
| Sniper isolated target cannot be found inside the sandbox | The target is under `/tmp`, `/var/tmp`, `/dev/shm` or `/run`, which are replaced in isolated mode | Keep isolated targets outside the replaced temp trees |
| Live feed stays idle | bcc is missing, Proc Hacker is not root, or the kernel cannot load the probes | Install `bcc`, run as root and check the kernel headers |
| DNS/TLS capture stays idle | Proc Hacker lacks root or `CAP_NET_RAW` | Run as root, or grant the capability explicitly |
| Persistence snapshots look incomplete | Unprivileged sessions cannot read root-only files or directories | Run as root for host-wide coverage |
| Some sockets or processes are hidden | Unprivileged visibility limits | Use root for the full table |
| ClamAV is unavailable | `clamscan` not installed or signatures missing | Install ClamAV and run `sudo freshclam` |
| System scan finds permission errors | Unprivileged scan cannot read root-only paths | Run as root for deeper coverage |
| Remove service + binary is blocked | The safety plan could not prove ownership, or the unit is package-managed/user-managed | Investigate the systemd unit and binary manually; do not bypass the guard casually |
| `proc-hacker: Permission denied` | Download lost the executable bit | `chmod +x ./proc-hacker` |
| `Exec format error` or the binary will not start | Wrong architecture or not Linux | Proc Hacker is Linux x86-64 only |
| Sniper target exits immediately | Target permissions, interpreter, arguments, working directory or sandbox visibility | Run it manually with the same args first. In isolated mode the target runs from `/tmp/work`; use arguments that do not depend on the original cwd |
| Sniper target reports `EOFError: EOF when reading a line` | The target called `input()` after its stdin was closed or the session already ended | Keep the session running and answer the prompt in the **stdin** row under **Target output**. Unbuffered Python targets also show their prompts there |
| Sniper target reports permission denied inside isolation | Bubblewrap mounts the host filesystem read-only and drops capabilities; `unshare` runs as the selected identity | Stage writable data under `/tmp/work` or a temp path inside the sandbox; use Host mode only for samples you trust |
| Evidence is hard to find | The binary stores data outside its own directory | Look in `${XDG_DATA_HOME:-~/.local/share}/proc-hacker/` |
| Full disk during capture | Evidence and capture copies accumulate | Reduce watchers/recordings; delete old artifacts or reports |

---

## Limitations

- **Heuristics, not proof.** False positives are expected on build hosts, containers, package managers and developer tools.
- **Sampling has gaps.** The process inventory refreshes about every 1.5 seconds; watchers poll about once per second. Process births are tracked specifically, but very short-lived file activity can be missed.
- **eBPF is narrow by design.** The per-PID tracker follows `openat` creates and writes only. The global feed covers exec, selected file writes, connect, memfd and ptrace. It does not trace every syscall, and only three per-process trackers can run concurrently.
- **The Live feed is root-only and in memory.** It is bounded, not a packet capture and not written to evidence by itself. Passive DNS/TLS capture records names and endpoints, not payloads.
- **Kernel and container support vary.** bcc/eBPF may be unavailable inside containers or on kernels without matching headers.
- **Persistence is point-in-time.** Snapshots cover the configured cron, systemd, boot, shell, autostart, SSH and loader paths, up to 40 retained snapshots. It is not a continuous integrity monitor and cannot read files outside your permissions.
- **Socket visibility depends on privileges.** An unprivileged analyst may see only their own sockets or a partial table.
- **ClamAV is optional and local.** Detection quality depends on the installed signatures; it is not a cloud verdict.
- **System scan is read-only and bounded.** Some directories are unreadable without root, and scan limits cap how many files are inspected.
- **Isolated Sniper is not a hardened sandbox.** It needs `bwrap`/`unshare` and user namespaces, shares the host kernel, replaces the temp trees, and cannot contain a kernel exploit. Resource limits are process rlimits plus a hard timeout, not cgroup isolation.
- **Sniper drop collection happens at the end.** Live file events are best-effort without root; the final sandbox scan is what guarantees drops are recorded before cleanup.
- **One Sniper session at a time.** A finished session stays available until a new target is launched.
- **No automatic cleanup.** Evidence and captured files remain until deleted.
- **No auto-update.** Replace the ELF manually when you download a newer build.
- **Not a replacement for an EDR or forensic suite.** Use it as a focused incident-response workbench.

