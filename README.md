# windows-research-suite

Independent tools for Windows security research with AI agents. Each tool is
its own repository, with its own README, tests and license. This repository
collects them as git submodules, so that one clone gets all of them.

## Tools

| Tool | What it does | License |
|---|---|---|
| [binja-agent-mcp](https://github.com/y637F9QQ2x/binja-agent-mcp) | An MCP (Model Context Protocol) server for Binary Ninja, built for LLM agents. It lets an MCP client find functions, read decompiled code, follow cross-references and calls, query data flow, and add names, types and comments. | GPL-3.0-or-later |
| [bn-orchestrator-mcp](https://github.com/y637F9QQ2x/bn-orchestrator-mcp) | An MCP server that runs the pure-Python cores of 40 Binary Ninja plugins without Binary Ninja, so an agent can triage a binary from its bytes: PE headers, sections, imports and exports, Windows syscall and ordinal resolution, NT types, Go, Nim, Qt and protobuf metadata recovery, string and IOC extraction, and packer and anomaly checks. | MIT |
| [windbg-hyperv-mcp](https://github.com/y637F9QQ2x/windbg-hyperv-mcp) | An MCP server for Windows kernel and user-mode debugging of one Hyper-V guest. It uses DbgEng over KDNET or a serial pipe, SSH and SCP into the guest, fixed host tasks for VM control, and optionally Frida, dbgsrv and TTD. | MIT |
| [hyperv-lpe-lab](https://github.com/y637F9QQ2x/hyperv-lpe-lab) | PowerShell scripts for a headless Hyper-V lab in which a Windows local privilege escalation is shown from a standard-user SSH session in the guest. | MIT |
| [win-agent-probes](https://github.com/y637F9QQ2x/win-agent-probes) | Command-line PowerShell probes for Windows security research. Each probe prints one JSON document. | MIT |
| [winremote-session-ext](https://github.com/y637F9QQ2x/winremote-session-ext) | An extension for winremote-mcp, the MCP server that controls a Windows desktop. It adds four read-only tools that report the state of the Windows logon session the server runs in, and it restricts how the server's HTTP endpoint can be exposed. | MIT |
| [ntscope-mcp](https://github.com/y637F9QQ2x/ntscope-mcp) | A read-only MCP server that reports the live NT state of one Windows guest: processes and their tokens, handle tables, object-manager directories, services, named pipes, ALPC ports, wait chains, memory maps, and AccessCheck results for other principals. The server runs on the host with the Python standard library only; a hash-verified collector runs in the guest over key-based SSH. | MIT |

Each README lists the tool's requirements, its security and trust model, and
its limitations. Read it before you install the tool.

## Which tool do I want?

| I want to | Start with | Runs on | You need |
|---|---|---|---|
| let an agent read, search and annotate a binary | binja-agent-mcp (MCP, stdio) | the analysis machine, next to Binary Ninja | a Binary Ninja edition with plugin access (not the free edition), Python 3.10 or later |
| triage and parse a binary (PE and more) with an agent, without a Binary Ninja license | bn-orchestrator-mcp (MCP, stdio) | any machine with the file | Python 3.10 or later, an MCP client |
| run a proof of concept from a standard-user SSH session in a Hyper-V guest, and fetch crash dumps, without MCP | hyperv-lpe-lab (PowerShell) | Hyper-V host and guest | Hyper-V, one elevated install, PowerShell 7.3 or later, a Windows guest with OpenSSH Server |
| let an agent debug that guest in kernel or user mode | hyperv-lpe-lab first, then windbg-hyperv-mcp (MCP, stdio) | Hyper-V host | the lab, the .NET 10 SDK, Debugging Tools for Windows, and KDNET in the guest for kernel debugging |
| get ACL, service, Procmon, RPC or crash dump facts as JSON | win-agent-probes (command line) | a lab VM, or any Windows | Windows PowerShell 5.1 or PowerShell 7; nothing to install for the pure-PowerShell probes (AccessChk, Process Monitor and kd.exe add more) |
| drive a Windows desktop with winremote-mcp and check its account and integrity level | winremote-session-ext (MCP, HTTP through an SSH tunnel) | the Windows desktop | Python 3.11.5 or later, winremote-mcp 0.4.24, an API key file |
| let an agent read the live processes, tokens, handles, objects, pipes and ALPC ports of a guest, and check what another account could open, without changing anything | ntscope-mcp (MCP, stdio) | a Windows analysis host, with its collector in the research VM | a Windows x64 guest with CPython 3.12 for all users and key-only admin SSH, Python 3.10 or later on the host, an MCP client |

This table only points you to a tool. The full requirements, the install
steps and the trust model are in each tool's README.

## How they fit together

binja-agent-mcp gives an agent access to the static analysis in Binary Ninja.
bn-orchestrator-mcp runs those plugins' pure cores on their own, so an agent can
parse and triage a binary from its bytes without a Binary Ninja license.
windbg-hyperv-mcp gives it kernel and user-mode debugging of a Hyper-V guest.
Its VM tools run the host tasks that hyperv-lpe-lab installs, and its guest
tools use the lab's guest SSH setup. In that lab, a proof runs in the guest
from a standard-user SSH session.

win-agent-probes are meant for a lab VM. Each probe prints its result as one
JSON document. Several of them do from a command line what is usually done in
a GUI tool, such as a Process Monitor capture, an RPC trace or a crash dump
triage.

winremote-session-ext adds session tools to winremote-mcp, which controls a
Windows desktop. With them, an agent can check which account, integrity level
and logon session the server runs in, and wait for a window to appear.

### windbg-hyperv-mcp on a hyperv-lpe-lab VM

Set up hyperv-lpe-lab first, then windbg-hyperv-mcp:

1. Follow hyperv-lpe-lab's
   [Install](https://github.com/y637F9QQ2x/hyperv-lpe-lab#install) steps 0
   to 4. In step 1, `-OperatorAccount` is the account that runs your MCP
   client: windbg-hyperv-mcp runs as that account and starts the lab's host
   tasks. If you want the `kd_*` tools later, add
   `-KdnetPort 50000 -KdnetRemoteAddress <lab network prefix>` to that run.
2. Build windbg-hyperv-mcp as its
   [Install](https://github.com/y637F9QQ2x/windbg-hyperv-mcp#install) section
   shows. Instead of copying `appsettings.example.json`, save this as
   `%USERPROFILE%\windbg-hyperv-mcp.json`, the file that section names, and
   fill in the lab's values. It is a complete first-run file: every key it
   leaves out keeps the default in the tool's
   [Configuration](https://github.com/y637F9QQ2x/windbg-hyperv-mcp#configuration)
   table.

   ```json
   {
     "Vm": {
       "VmName": "<the -VmName you gave Install-HvLab.ps1>",
       "Lab": "lab1",
       "GuestIpAddress": "<GuestAddress from the lab's config.json>",
       "GuestUsername": "<AdminAccount from the lab's config.json>",
       "HostPrivateKeyPath": "%USERPROFILE%\\.ssh\\hvlab_admin_ed25519",
       "KnownHostsFile": "%USERPROFILE%\\.ssh\\hvlab_known_hosts",
       "StrictHostKeyChecking": "yes"
     },
     "Policy": {
       "KernelDebug": "Disabled"
     }
   }
   ```

Notes on these values:

- `VmName`, `Lab`, `GuestIpAddress` and `GuestUsername` are the four required
  `Vm.*` values. `Lab` is the `-Lab` name of the install. The lab's
  `config.json` is `%LOCALAPPDATA%\HyperVLpeLab\config.json`. If you installed
  the lab with `-InstallRoot`, set `Vm.InstallRoot` to that same path; the
  default matches a default lab install.
- `GuestIpAddress` must be an IPv4 literal, the same one as the lab's
  `GuestAddress`, so that it matches the host key line that lab step 4 wrote.
  The server takes no DNS name or IPv6 address, and it has no SSH port
  setting, so keep the lab's `SshPort` at 22.
- The key paths use `%USERPROFILE%`, not `~` as in the lab's config: the
  server expands environment variables but needs a fully qualified path.
- `StrictHostKeyChecking` `yes` with the lab's `hvlab_known_hosts` reuses the
  guest host key that you compared in lab step 4, so the server never trusts
  a new key by itself. This is stricter than the default `accept-new`.
- The guest tools then run as the lab's admin account, elevated. For a
  standard-user proof, use the lab's standard-user SSH role (`Invoke-HvLabSsh.ps1`;
  see its [SSH guide](https://github.com/y637F9QQ2x/hyperv-lpe-lab/blob/main/docs/ssh.md)).
- `Policy.KernelDebug` `Disabled` is the most restrictive value: the `kd_*`
  tools are not registered, and no KDNET key is needed, so you can try the
  `vm_*` and `guest_*` tools first. After hyperv-lpe-lab's
  [KDNET guide](https://github.com/y637F9QQ2x/hyperv-lpe-lab/blob/main/docs/kdnet-and-dumps.md),
  set it back to `Attended`, the default, and add
  `KernelDebug.Kdnet.Port` (the lab's `KdnetPort`) and
  `KernelDebug.Kdnet.Key` (the key that `bcdedit /dbgsettings` printed).

Then register the server with your MCP client as windbg-hyperv-mcp's
[Install](https://github.com/y637F9QQ2x/windbg-hyperv-mcp#install) section
shows; it points `WINDBG_HYPERV_MCP_CONFIG` at this file.

The server checks the file at startup, prints every problem to stderr and
exits with code 2 if it finds one.

## Clone

```powershell
git clone --recursive https://github.com/y637F9QQ2x/windows-research-suite
```

After a clone without `--recursive`, run `git submodule update --init`. Each
submodule is pinned to one commit of the tool's repository. Each tool's
requirements and install steps are in its own README.

You already have every tool: skip the `git clone` step in a tool's README.
The tool's folder, for example `windows-research-suite\binja-agent-mcp`, is
the `<repo>` or `<repository>` in its commands.

GitHub's Download ZIP does not include the submodules; the tool folders come
out empty. Use git, or download each tool's own repository.

To update later:

```powershell
git pull
git submodule update --init --recursive
```

`git pull` alone leaves the tool folders at their old commits.

To get only one tool, clone its repository directly, or run
`git submodule update --init win-agent-probes` in a clone made without
`--recursive`.

Keep the clone path short and in a location only you or administrators can
write to, such as a folder under your user profile (`%USERPROFILE%\src`). A
new folder created directly under `C:\` grants write access to all
authenticated users by default, which the tools' own trust models warn
against. Under a deep folder a recursive clone can fail with "Filename too
long"; add `-c core.longpaths=true` to the `git clone` command above if it
does.

## Try one tool now

win-agent-probes runs from the clone with nothing to install:

```powershell
cd windows-research-suite
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\win-agent-probes\probes\Find-PeConstant.ps1 -Path C:\Windows\System32\ntdll.dll -Constant 0xC0000022 -SummaryOnly
```

It changes nothing on the system and prints one JSON document.
`-ExecutionPolicy Bypass` applies to this one process only. With
`-SummaryOnly`, the document's `summary` reports the match count
(`totalHits`) for the constant 0xC0000022 (STATUS_ACCESS_DENIED) in
`ntdll.dll`; omit `-SummaryOnly` to get each offset. The other probes are
listed in the
[win-agent-probes README](https://github.com/y637F9QQ2x/win-agent-probes#probes).

## Authorized use

The tools are for authorized security research in your own isolated lab. Use
them only on hosts and virtual machines that you own or are allowed to test.

## Related projects

The author's blog: [y637f9qq2x.com](https://y637f9qq2x.com).

## Credits and license

Written by Kazuma Matsumoto ([y637F9QQ2x](https://github.com/y637F9QQ2x)).
Two tools are modified versions of other projects: binja-agent-mcp of
[Binary Ninja MCP](https://github.com/fosdickio/binary_ninja_mcp) by fosdickio
and CX330Blake, and windbg-hyperv-mcp of
[windbg-mcp](https://github.com/memoryforensics1/windbg-mcp) by
memoryforensics1. winremote-session-ext extends
[winremote-mcp](https://github.com/dddabtc/winremote-mcp) by dddabtc and the
winremote contributors, and contains no upstream files. Each tool's README
gives the full credits.

License: MIT, Copyright (c) 2026 Kazuma Matsumoto, for this repository's own
files. See [LICENSE](LICENSE). Every tool keeps its own license, listed in the
table above and in the LICENSE file of its repository.

This repository is not affiliated with or endorsed by Vector 35, Microsoft or
the upstream authors. Binary Ninja is a trademark of Vector 35 Inc. Windows,
Hyper-V and WinDbg are trademarks of Microsoft.
