![Hacking Lab, in ANSI block art, next to an old monitor with a skull on the screen](assets/banner.png)

[![Ubuntu 26.04 LTS](https://img.shields.io/badge/Ubuntu-26.04_LTS-E95420?style=for-the-badge&labelColor=000000&logo=ubuntu&logoColor=E95420)](#build-the-vm) [![Also Debian and WSL](https://img.shields.io/badge/Also-Debian_%2B_WSL-A80030?style=for-the-badge&labelColor=000000)](#other-systems-and-wsl) [![Works on Intel and ARM64](https://img.shields.io/badge/CPU-Intel_%2B_ARM64-0000AA?style=for-the-badge&labelColor=000000)](#build-the-vm) [![Setup: one command](https://img.shields.io/badge/Setup-One_command-AA0000?style=for-the-badge&labelColor=000000)](#with-the-script-recommended) [![Apache 2.0 license](https://img.shields.io/badge/License-Apache_2.0-555555?style=for-the-badge&labelColor=000000)](LICENSE) [![Xen Cyber Academy: get early access](https://img.shields.io/badge/Xen_Cyber_Academy-Early_access-007A7A?style=for-the-badge&labelColor=000000)](https://xen.world/academy)

# hacking-lab

Turn a blank Ubuntu VM into a hacking lab for professional work and practice: penetration testing, security consulting, red teaming, bug bounty and Hack The Box.

> **Learn to hack, and get paid for it.** The Xen Cyber Academy gives you a guide for every step and feedback on your work. [Get early access](https://xen.world/academy)

A lot of people start with Kali Linux, and Kali is all right. But it comes with a lot you don't need. Setting up your own Ubuntu VM teaches you Linux, and you know what every tool in it is for.

This list keeps to one main pick for each job, and one script installs almost all of it.

New to this? [This page](https://xen.world/academy/hacking-lab) shows you how to set it up, step by step, with pictures.

![A fresh lab: the Apps menu open on Smart Contracts, and Slither reporting a reentrancy bug in a terminal](assets/screenshots/smart-contracts.webp)

## Contents

- [Build the VM](#build-the-vm)
  - [Other systems and WSL](#other-systems-and-wsl)
  - [On a VPS](#on-a-vps)
- [Install the tools](#install-the-tools)
  - [With the script (recommended)](#with-the-script-recommended)
  - [With an AI agent](#with-an-ai-agent)
  - [Update it or change it](#update-it-or-change-it)
  - [Built-in protection](#built-in-protection)
- [What a fresh lab looks like](#what-a-fresh-lab-looks-like)
- [Everyday tools](#everyday-tools)
- [Bug bounty and web](#bug-bounty-and-web)
  - [Recon](#recon)
  - [Content discovery and fuzzing](#content-discovery-and-fuzzing)
  - [Testing](#testing)
  - [Takeovers and supply chain](#takeovers-and-supply-chain)
  - [DNS and callbacks](#dns-and-callbacks)
  - [Specialist tools by OWASP category](#specialist-tools-by-owasp-category)
  - [Specialist tools by technology](#specialist-tools-by-technology)
- [Smart contracts (EVM)](#smart-contracts-evm)
- [Hack The Box and OSCP](#hack-the-box-and-oscp)
  - [Scanning and exploits](#scanning-and-exploits)
  - [Privilege escalation](#privilege-escalation)
  - [Password cracking](#password-cracking)
  - [Pivoting](#pivoting)
- [Active Directory and red team](#active-directory-and-red-team)
- [Cloud](#cloud)
- [Reversing and mobile](#reversing-and-mobile)
- [AI](#ai)
- [Wordlists and payloads](#wordlists-and-payloads)
- [References](#references)
- [Places to practice](#places-to-practice)
- [Contributing](#contributing)
- [Xen Cyber Academy](#xen-cyber-academy)

## Build the VM

1. Install a VM app: [UTM](https://mac.getutm.app) or [VMware Fusion](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) on a Mac, or [VirtualBox](https://www.virtualbox.org/wiki/Downloads) on Windows.
2. Install [Ubuntu 26.04 LTS](https://ubuntu.com/download/desktop) in it. On an Apple Silicon Mac, get the ARM64 version. Give the VM at least 50 GB of disk and 6 GB of memory. The full lab takes about 21 GB.
3. Shut the VM down, remove the Ubuntu disc (the ISO file) from its CD/DVD drive in the VM's settings, and start it again.
4. Take a snapshot before you install anything else. If you break something, you go back to it.

### Other systems and WSL

Ubuntu 26.04 is the one we recommend, and the one a fresh lab is designed for. The setup also runs on these:

| System | What you get |
| --- | --- |
| Ubuntu 24.04 or newer | Everything. On 24.04, the Apps menu has a plainer look and there's no fastfetch. |
| Debian 13 or newer, with GNOME | Everything, with Debian's own dock and window style. The Apps menu has a plainer look, and a few small apps like Calendar stay, because Debian's desktop needs them. |
| Linux Mint, Pop!_OS and others built on Ubuntu or Debian | Every tool. A fresh lab needs the GNOME desktop, so with any other desktop you get tools only. |
| Ubuntu or Debian in WSL 2 on Windows | Every tool. There's no Linux desktop, so it's always tools only. |

It doesn't run on Kali or Parrot, because they come with their own tools and this lab is meant to replace them. It doesn't run on Fedora or Arch either, or on macOS or Windows itself. Use a VM or WSL there.

In VirtualBox, Debian doesn't have the package for copy and paste and screen resizing. Add [Guest Additions](https://www.virtualbox.org/manual/ch04.html) yourself if you want those.

**On Debian,** the installer leaves out `sudo` if you give root a password. If yours did, the setup tells you how to add it.

**In WSL:**

1. In PowerShell, run `wsl --install -d Ubuntu-26.04`, or use `Debian` instead.
2. Open it, and [run the script](#with-the-script-recommended) like you would in a VM. It needs WSL 2 with systemd on. If something's off, it tells you what to change.
3. Leave the window open until it's done, because WSL stops when you close it.

Burp, Ghidra and Wireshark open in their own windows on Windows 11, and on Windows 10 with the newest WSL. A few things work better in a VM:

- **Listeners.** Other machines can't reach a reverse shell or Responder in WSL unless you turn on [mirrored networking](https://learn.microsoft.com/windows/wsl/networking#mirrored-mode-networking).
- **Keeping things apart.** WSL can open your Windows files and run Windows programs, so a VM is safer for malware and exploits you don't trust. `sandbox` hides your Windows files too.
- **Snapshots.** WSL doesn't have them, but `wsl --export` in PowerShell saves a copy.

### On a VPS

A VPS is good for long scans, and for listeners the internet can reach. Get one with Ubuntu 24.04 or newer, or Debian 13. Then [run the script](#with-the-script-recommended) over SSH. It sees that there's no desktop and installs the **server** setup, or you can ask for it yourself with `bash setup.sh --server`.

You get every tool that works in a terminal, with `tshark` in place of Wireshark. It leaves out Ghostty, Burp Suite, Ghidra, CyberChef, firepwn, BloodHound, MobSF and Juice Shop, because you use those in a window or a browser. The collectors for BloodHound are still there.

- **Logged in as root?** Most companies start you off that way. The setup gives you the commands to make a normal user who can log in with the same SSH key.
- **Size.** We suggest 4 GB of memory and 40 GB of disk. With less than about 3 GB of memory, building the tools can run out, so the setup first gives you a command that adds swap.
- **You can disconnect** while it installs. See how it's going with `hacking-lab status`.
- **Nothing is opened to the internet.** The setup doesn't start any servers, change your firewall or touch your SSH settings. But many VPSes have no firewall, so anyone can reach a listener as soon as you start one.
- **Check the rules first.** Many VPS companies don't allow scanning, even when the target gave you permission.

Taking the OSCP? OffSec expects you to use Kali for the exam, so keep a Kali VM for that.

## Install the tools

You don't have to install all of this by hand. [setup.sh](setup.sh) installs the tools on this list, on Intel, AMD and ARM64, and checks that they start. You add the Burp and browser extensions yourself, along with anything that needs its own public server. The tools in the [AI](#ai) section are only added if you ask for them.

There are three ways to set it up:

- **Fresh lab** - Best for a new VM. You get every tool, plus an Apps menu sorted by category like Kali's, zsh, a wallpaper, a dark theme, scrolling that moves the way a Mac's does, and a Firefox that opens straight to a homepage with the links you'll use most. Ctrl+Alt+T opens [Ghostty](https://ghostty.org), the terminal the lab uses. It also removes apps you don't need in a lab, like the office suite, email, music and games. [See what it looks like](#what-a-fresh-lab-looks-like).
- **Tools only** - Installs every tool, turns on [Safe Chain](#built-in-protection) in your terminal, and leaves the rest of your system alone. This is the one for WSL.
- **Server** - Only the tools that work in a terminal, for a [VPS](#on-a-vps) or any machine without a desktop.

You can add any of these packs to each one. A server skips the apps that need a window:

- **notes** - [Obsidian](https://obsidian.md) for notes and reports, and [KeePassXC](https://keepassxc.org) for passwords.
- **code** - [VS Code](https://code.visualstudio.com), for reading source code and writing your own tools.
- **network** - [FreeRDP](https://www.freerdp.com) and [smbclient](https://www.samba.org) for Windows machines, [ProxyChains](https://github.com/rofl0r/proxychains-ng) to send any tool through a proxy, and [socat](http://www.dest-unreach.org/socat/) to connect and forward almost anything.
- **terminal** - [fzf](https://github.com/junegunn/fzf) and [ripgrep](https://github.com/BurntSushi/ripgrep) for fast searching, [rlwrap](https://github.com/hanslub42/rlwrap) for history in basic shells, and [ExifTool](https://exiftool.org) for hidden details in files. It adds [zsh](https://www.zsh.org) too, which a fresh lab always has.
- **ai** - [T3 Code](https://t3.codes), an app for AI agents like Claude Code and Codex, and the tools in the [AI](#ai) section. Pi-Bolt with your own pi-settings has its own name, `pi`, so it is never part of `ai` or `all`.

### With the script (recommended)

This is the easiest way. Open a terminal in your VM, WSL or VPS and paste this in:

```bash
sudo apt update; sudo apt install -y git python3
git clone https://github.com/edubrunaldi/hacking-lab.git
cd hacking-lab && bash setup.sh
```

![The setup in a terminal, with a colorful progress bar at 49% and a smaller bar for each group of tools](assets/screenshots/installer.webp)

It asks how to set up the lab, which extra apps you want, and whether you want AI in it. For apps and AI you can take everything, nothing, or pick from a list. Then it shows you the progress. You can close the window and it keeps installing. To skip the questions, put your answers in the command:

```bash
bash setup.sh --fresh --with all
bash setup.sh --tools
bash setup.sh --server
bash setup.sh --with notes,network
bash setup.sh --tools --with all
bash setup.sh --fresh --with all,ai
```

`all` is every pack except `ai`, so you only get AI tools when you ask for them. You can also name one app or tool, like `--with obsidian,t3code` or `--with pi`.

After a fresh lab, log out and back in to see the Apps menu.

### With an AI agent

Already use a coding agent? It can set up the lab for you instead. [AGENTS.md](AGENTS.md) tells it how to run the script and fix anything that breaks. It asks which setup you want, whether to add the extra software, and whether you want AI in the lab. Then it does the rest.

The agent runs on your own computer and sets up the VM from there, so you don't have to sign in to anything inside the VM. These steps use [Claude Code](https://code.claude.com/docs/en/setup), which needs a paid Claude plan or an API account. Other coding agents that read `AGENTS.md` can follow it too.

1. In your VM, open a terminal, turn on SSH, and get the VM's address and your username:

   ```bash
   sudo apt update; sudo apt install -y openssh-server
   hostname -I
   whoami
   ```

2. On your own computer, [install Claude Code](https://code.claude.com/docs/en/setup). Then download this repo and start it:

   ```bash
   git clone https://github.com/edubrunaldi/hacking-lab.git
   cd hacking-lab
   claude
   ```

3. Tell it where the VM is, using what step 1 printed:

   > Set up my hacking lab. The VM is username@address.

It asks you three multiple choice questions. Then it gives you one command to paste, and you type the VM's password. That's all you have to do.

### Update it or change it

The setup adds a `hacking-lab` command to your VM. It works from any folder, so you can delete the one you downloaded.

| Command | What it does |
| --- | --- |
| `hacking-lab upgrade` | Gets the newest setup and updates everything. It remembers your choices. |
| `hacking-lab add code` | Adds a pack, or one app or tool. |
| `hacking-lab info` | Lists what's installed and how to use it. |
| `hacking-lab status` | Shows the progress, then what worked and what failed. |
| `hacking-lab look` | Sets the wallpaper and theme again. |
| `hacking-lab default-look` | Goes back to your system's own wallpaper, theme, fastfetch logo and scrolling. |

Is your lab from before this command? Run `git pull && bash setup.sh` in the `hacking-lab` folder once, and you'll have it.

### Built-in protection

Hackers get hacked too. The usual way in is a package with malware in it, or an exploit that attacks whoever runs it. Both setups come with two tools for that.

**[Safe Chain](https://github.com/AikidoSec/safe-chain) checks what you install.** It's made by Aikido, and it's already on. Use pip, npm and similar tools in your terminal like you normally would. It blocks packages with known malware, and holds back anything less than two days old, because most bad packages are caught by then.

| Command | What it does |
| --- | --- |
| `pip safe-chain-verify` | Checks that it's on. |
| `safe-chain teardown` | Turns it off. |
| `safe-chain setup` | Turns it back on. |

**`sandbox` runs code you don't trust.** Use it for an exploit you just downloaded, or a script a stranger sent you. The code only sees the folder you're in. It can't read your other files or your keys, and it has no internet.

```bash
cd ~/Downloads/some-exploit
sandbox python3 exploit.py                    # no internet
sandbox --net python3 exploit.py 10.10.10.5   # when it has to reach a target
sandbox                                       # opens a shell in there
```

| Safe Chain blocks a bad package | A script looks for keys in the sandbox |
| --- | --- |
| ![Safe Chain stopping the install of its makers' test package, which is marked as malware](assets/screenshots/safe-chain.webp) | ![A script in the sandbox that looks for private keys, finds nothing and has no internet](assets/screenshots/sandbox.webp) |

**The setup is careful too:**

- **Official installs.** Every tool comes from its own makers, the way they say to install it. You get the newest version each time.
- **Straight from the repo when it's behind.** Some tools go months without a new release while the code keeps improving. For those, like Impacket and nuclei, you get the current code from their repo.
- **Two days for packages.** Python, Ruby and npm packages have to be public for two days before the setup uses them.

## What a fresh lab looks like

The hacking tools are in the Apps menu in the top bar, sorted by what they're for. Click a command line tool and a terminal opens with its help, ready for you to type.

| pwndbg, stopped where a program checks its password | badsecrets, finding the weak key that signed a token |
| --- | --- |
| ![The Reversing and Mobile menu beside pwndbg, which shows both strings being compared](assets/screenshots/reversing.webp) | ![badsecrets reporting the known secret behind a JSON Web Token](assets/screenshots/weak-secrets.webp) |

Firefox opens on this page. Paste in something you found, like a hash, a token or a leaked key, and it tells you what it is. Below that are links to bug bounty sites, practice labs and cheat sheets.

![Firefox on the lab's homepage, with a search box that asks what you found and six columns of links](assets/screenshots/homepage.webp)

Type `fastfetch` in a terminal to see your VM's details next to the lab's flask.

The lab comes with these [wallpapers](wallpapers), all 4K, and starts with the first one. To switch, open Settings in the VM and go to Appearance. The icons, menu style, terminal colors, fastfetch logo and Firefox homepage are in [theme](theme).

| | Dot field | Skeleton key | Pin tumbler |
| --- | --- | --- | --- |
| **Vibrant** | ![Waves of glowing dots in blue, violet, pink and orange, with the Xen logo](wallpapers/dot-field.jpg) | ![A gold skeleton key on blue, violet and pink, with the Xen logo](wallpapers/skeleton-key.jpg) | ![A line drawing of a lock being picked, on bright blue, with the Xen logo](wallpapers/pin-tumbler.jpg) |
| **Dark** | ![Waves of teal, violet and amber dots on black, with the Xen logo](wallpapers/dot-field-dark.jpg) | ![A dotted skeleton key on black, with the Xen logo](wallpapers/skeleton-key-dark.png) | ![A line drawing of a lock being picked, on black, with the Xen logo](wallpapers/pin-tumbler-dark.png) |

## Everyday tools

- [Docker](https://docs.docker.com/engine/install/ubuntu/) - Runs tools and practice targets in containers.
- [Go](https://go.dev/doc/install) - Many of the tools below are written in it.
- [pipx](https://pipx.pypa.io) - Installs each Python tool in its own space, so they don't break each other.
- [tmux](https://github.com/tmux/tmux) - Many terminals in one window, and they keep running if you disconnect.
- [Ghostty](https://ghostty.org) - A fast terminal emulator. It's the default terminal: Ctrl+Alt+T opens it, and it's what `x-terminal-emulator` and the Apps menu's terminal launch. Ubuntu 26.04 and newer have it in their packages; on Ubuntu 24.04, Debian 13 and Linux Mint it comes from the [community .deb](https://github.com/mkasberg/ghostty-ubuntu) that the Ghostty site links to. It needs a desktop, so a server doesn't get it.
- [jq](https://jqlang.org) - Reads and filters JSON.
- [dig](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility) - Looks up DNS records. Part of BIND.
- [OpenVPN](https://openvpn.net/community-docs/) - Connects you to Hack The Box and other labs.
- [CyberChef](https://gchq.github.io/CyberChef/) - Encodes, decodes and converts almost anything, in your browser.

## Bug bounty and web

### Recon

- [subfinder](https://github.com/projectdiscovery/subfinder) - Finds subdomains from public sources.
- [httpx](https://github.com/projectdiscovery/httpx) - Checks which hosts are live and what they run.
- [katana](https://github.com/projectdiscovery/katana) - Crawls a site to map its pages and endpoints.
- [hakoriginfinder](https://github.com/hakluke/hakoriginfinder) - Finds the real server behind a WAF or proxy, from a list of IP addresses.

### Content discovery and fuzzing

- [dirsearch](https://github.com/maurosoria/dirsearch) - Finds hidden files and folders.
- [ffuf](https://github.com/ffuf/ffuf) - Fuzzes parameters, virtual hosts and anything else in a request.
- [REcollapse](https://github.com/0xacb/recollapse) - Generates odd characters that slip past input filters and WAFs. Use them in ffuf or Burp.

### Testing

- [Burp Suite](https://portswigger.net/burp/communitydownload) - Reads, changes and replays web requests. Learn this one first.
- [HUNT](https://github.com/bugcrowd/HUNT) - A Burp extension that points out parameters worth testing. That part needs Burp Pro; the free Burp only gets its testing checklists.
- [Autorize](https://github.com/Quitten/Autorize) - A Burp extension that repeats your requests as another user, to find pages and data they shouldn't be able to reach.
- [HTTP Request Smuggler](https://github.com/PortSwigger/http-request-smuggler) - A Burp extension that finds and helps exploit request smuggling.
- [CSPT](https://github.com/doyensec/CSPTBurpExtension) - A Burp extension for client-side path traversal.
- [nuclei](https://github.com/projectdiscovery/nuclei) - Scans for known bugs using community templates.
- [sqlmap](https://github.com/sqlmapproject/sqlmap) - Finds and exploits SQL injection. Not allowed in the OSCP exam.
- [git-dumper](https://github.com/arthaud/git-dumper) - Downloads the source code from an exposed `.git` folder.
- [Sourcemapper](https://github.com/denandz/sourcemapper) - Rebuilds a site's original JavaScript files from an exposed source map.
- [jsluice](https://github.com/BishopFox/jsluice) - Pulls links, paths and secrets out of JavaScript files.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - Finds leaked keys and passwords in code, and checks if they still work.
- [Titus](https://github.com/praetorian-inc/titus) - Finds leaked keys and passwords in files and code. Its Burp extension spots them while you browse, and it's ready to add from `~/tools/titus`.
- [Vespasian](https://github.com/praetorian-inc/vespasian) - Maps a site's API from its traffic, even when there are no docs for it. It reads Burp exports too. For a target on a private address, like a Hack The Box machine, add `--dangerous-allow-private`.
- [Hadrian](https://github.com/praetorian-inc/hadrian) - Checks if one user can reach another user's data through an API. Give it the API's docs, or Vespasian's map with a `security` line added to each endpoint that needs a login. It sends real write and delete requests, and `--dry-run` shows what it would test first.
- [Malicious PDF](https://github.com/jonaslejon/malicious-pdf) - Makes test PDFs for upload forms, PDF converters and viewers.
- [Semgrep](https://github.com/semgrep/semgrep) - Searches source code for bugs. It comes with [Trail of Bits' rules](https://github.com/trailofbits/semgrep-rules): `semgrep --config ~/tools/semgrep-rules .`

### Takeovers and supply chain

- [subjack](https://github.com/haccer/subjack) - Finds subdomains that can be taken over.
- [supplyshark](https://github.com/haccer/supplyshark) - Finds unclaimed package names, npm scopes and domains that public code depends on.

### DNS and callbacks

- [interactsh](https://github.com/projectdiscovery/interactsh) - Catches DNS and HTTP callbacks, for finding blind bugs like SSRF and XXE. Works straight away on public servers.
- [surf](https://github.com/assetnote/surf) - Filters a list of hosts down to the ones worth targeting through an SSRF.
- [OOB-Server](https://github.com/JuxhinDB/OOB-Server) - Sets up your own BIND server to catch DNS callbacks. Needs a domain and a separate server.

### Specialist tools by OWASP category

Each of these goes deep on one kind of bug. The labels are from the [OWASP Top 10:2025](https://owasp.org/Top10/2025/). A09 is about logging, which you can rarely test from the outside, so it has no pick.

- [SSRFmap](https://github.com/swisskyrepo/SSRFmap) - **A01 Broken Access Control.** Tests and exploits SSRF from a saved Burp request.
- [sj](https://github.com/BishopFox/sj) - **A02 Security Misconfiguration.** Takes an exposed Swagger file and checks each endpoint for weak authentication.
- [Gato-X](https://github.com/AdnaneKhan/gato-x) - **A03 Software Supply Chain Failures.** Finds GitHub Actions workflows that can be exploited.
- [badsecrets](https://github.com/blacklanternsecurity/badsecrets) - **A04 Cryptographic Failures.** Checks if cookies and tokens were signed with a known or weak secret.
- [ezXSS](https://github.com/ssl/ezXSS) - **A05 Injection.** Catches blind XSS and alerts you when a payload fires. Needs a public server.
- [DOMLogger++](https://github.com/kevin-mizu/domloggerpp) - **A05 Injection.** A browser extension for tracking down DOM XSS.
- [pphack](https://github.com/edoardottt/pphack) - **A05 Injection.** Scans for client-side prototype pollution.
- [H2SpaceX](https://github.com/nxenon/h2spacex) - **A06 Insecure Design.** A Python library for race conditions, using the single-packet attack.
- [Reset Tolkien](https://github.com/AethliosIK/reset-tolkien) - **A07 Authentication Failures.** Finds password reset tokens that are based on the time.
- [PHPGGC](https://github.com/ambionics/phpggc) - **A08 Software or Data Integrity Failures.** Builds PHP deserialization payloads for common frameworks.
- [ysoserial](https://github.com/frohoff/ysoserial) - **A08 Software or Data Integrity Failures.** The same idea for Java, with payloads for common libraries.
- [Schemathesis](https://github.com/schemathesis/schemathesis) - **A10 Mishandling of Exceptional Conditions.** Sends odd inputs to an API to find crashes and skipped validation.

### Specialist tools by technology

- [Clairvoyance](https://github.com/nikitastupin/clairvoyance) - **GraphQL.** Recovers the schema when introspection is turned off.
- [gRPC-Web Coder](https://github.com/nxenon/grpc-pentest-suite) - **gRPC-Web.** A Burp extension that makes the traffic readable without the `.proto` files.
- [firepwn](https://github.com/0xbigshaq/firepwn-tool) - **Firebase.** A web page you run yourself to check what a project's security rules let you read, write and delete.
- [aura-inspector](https://github.com/google/aura-inspector) - **Salesforce.** Finds exposed records in Experience Cloud sites.
- [snowpick](https://github.com/BishopFox/snowpick) - **ServiceNow.** Finds data that a site shows to anyone.
- [WPScan](https://github.com/wpscanteam/wpscan) - **WordPress.** Finds vulnerable plugins, themes and versions. Needs a free API token for the vulnerability data.

## Smart contracts (EVM)

- [Foundry](https://github.com/foundry-rs/foundry) - Builds, tests and forks contracts. Use it to write proofs of concept.
- [Slither](https://github.com/crytic/slither) - Checks Solidity and Vyper code for known problems.
- [heimdall-rs](https://github.com/Jon-Becker/heimdall-rs) - Decompiles contracts that have no published source.
- [DeFiHackLabs](https://github.com/SunWeb3Sec/DeFiHackLabs) - Real DeFi hacks, rebuilt in Foundry so you can run and study them.

## Hack The Box and OSCP

### Scanning and exploits

- [Nmap](https://nmap.org) - Finds open ports and what's running on them.
- [Wireshark](https://www.wireshark.org) - Shows the traffic on your network, packet by packet.
- [searchsploit](https://www.exploit-db.com/searchsploit) - Searches Exploit-DB from your terminal.
- [Metasploit](https://github.com/rapid7/metasploit-framework) - Exploits, payloads and listeners. On the OSCP, you can use its modules on one target only.

### Privilege escalation

- [linPEAS and winPEAS](https://github.com/peass-ng/PEASS-ng) - Search Linux and Windows for ways to get root or admin.
- [lse](https://github.com/diego-treitos/linux-smart-enumeration) - Checks Linux for ways to get root, and shows only the serious ones first. Add `-l1` to see more.
- [traitor](https://github.com/liamg/traitor) - Finds ways to get root on Linux, and can use them for you. Add `-c` to only look. The OSCP doesn't allow tools that exploit automatically.
- [pspy](https://github.com/DominicBreuker/pspy) - Watches Linux processes and scheduled jobs without needing root.

### Password cracking

- [hashcat](https://hashcat.net/hashcat/) - Cracks hashes fast, using your graphics card.
- [John the Ripper](https://github.com/openwall/john) - Cracks hashes, and pulls them out of zip files, SSH keys and more.

### Pivoting

- [ligolo-ng](https://github.com/nicocha30/ligolo-ng) - Reaches networks behind a machine you've compromised, like a VPN.

## Active Directory and red team

- [Sliver](https://github.com/BishopFox/sliver) - Controls the machines you've gained access to from one place (C2). Works with Windows, macOS and Linux.
- [Impacket](https://github.com/fortra/impacket) - Python scripts for working with Windows protocols.
- [NetExec](https://github.com/Pennyw0rth/NetExec) - Tests credentials and lists shares across many hosts. It replaced CrackMapExec.
- [BloodHound CE](https://github.com/SpecterOps/BloodHound) - Draws the paths from the user you have to Domain Admin.
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm) - Gives you a Windows shell when you have a password or hash.
- [Certipy](https://github.com/ly4k/Certipy) - Finds and abuses weak certificate services (AD CS).
- [Responder](https://github.com/lgandx/Responder) - Captures hashes from Windows name lookups on the network.
- [adidnsdump](https://github.com/dirkjanm/adidnsdump) - Lists the internal DNS records, using any domain account.
- [Coercer](https://github.com/p0dalirius/Coercer) - Makes a Windows server log in to your machine, so you can relay it.
- [krbrelayx](https://github.com/dirkjanm/krbrelayx) - Relays Kerberos logins, and abuses unconstrained delegation.
- [MANSPIDER](https://github.com/blacklanternsecurity/MANSPIDER) - Searches file shares across a network for passwords and other sensitive data.
- [SCCMHunter](https://github.com/garrettfoster13/sccmhunter) - Finds and attacks SCCM, which companies use to manage their Windows machines.

## Cloud

- [CloudFox](https://github.com/BishopFox/cloudfox) - Shows what an attacker could reach in an AWS, Azure or Google Cloud account.
- [Pacu](https://github.com/RhinoSecurityLabs/pacu) - Attacks AWS accounts, with modules for each step.
- [AzureHound](https://github.com/SpecterOps/AzureHound) - Collects Azure and Entra ID data for BloodHound.

## Reversing and mobile

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Turns compiled programs back into readable code.
- [pwndbg](https://github.com/pwndbg/pwndbg) - Makes GDB far easier to read for exploit work.
- [pwntools](https://github.com/Gallopsled/pwntools) - Writes exploits in Python. Start your script with `from pwn import *`.
- [jadx](https://github.com/skylot/jadx) - Turns Android apps back into Java.
- [hermes-dec](https://github.com/P1sec/hermes-dec) - Decompiles React Native apps built with Hermes, where jadx can't read the main code.
- [Blutter](https://github.com/worawit/blutter) - Reverses Flutter apps. Android arm64 only.
- [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) - Scans Android and iOS apps and reports what it finds.
- [Frida](https://github.com/frida/frida) - Changes how an app behaves while it runs.
- [Frida interception scripts](https://github.com/httptoolkit/frida-interception-and-unpinning) - Ready-made Frida scripts that get past certificate pinning, so you can see an app's traffic.
- [Objection](https://github.com/sensepost/objection) - Explores and tests mobile apps from your terminal, built on Frida.

## AI

The setup asks if you want AI in your lab. You can take everything here, only T3 Code, Pi with its own settings, a few you pick, or nothing. Already set up without it? Run `hacking-lab add ai`, or name the ones you want, like `hacking-lab add t3code promptfoo` or `hacking-lab add pi`.

**[T3 Code](https://t3.codes) is one app for your AI agents.** It's free and [open source](https://github.com/pingdotgg/t3code), and it runs Claude Code, Codex and others with the account you already have. To get started:

1. Open T3 Code from the Apps menu. Its welcome page installs your agent and signs you in.
2. Go to Settings > Threads > Permissions and pick **Supervised**. It starts on Full access, where your agent runs commands without asking you first.
3. Picked an add-on that plugs into your agent? Open any folder in T3 Code and paste this:

   ```text
   Run "hacking-lab guide", then finish my AI add-ons.
   ```

Your agent connects the ones you picked and walks you through any clicks in Burp or Ghidra. T3 Code sends its makers some usage data, like which models you use, but not your code or prompts. You can turn that off in Settings > General. Prefer another app, or your terminal? The add-ons work there too, and each link has the instructions.

- [Burp MCP Server](https://github.com/PortSwigger/mcp-server) - The official Burp extension that lets your AI agent read your Burp traffic and send requests. It asks you first. Works with the free Burp and most agents.
- [Ghidra MCP](https://github.com/bethington/ghidra-mcp) - Lets your AI agent read a program in Ghidra and explain what it does. Get the release that matches your Ghidra version. Works with most agents.
- [fourfold](https://github.com/defuse/fourfold) - Audits a codebase with Claude Code against one rule you set, then tries to disprove every bug it finds.
- [Cloudflare security-audit-skill](https://github.com/cloudflare/security-audit-skill) - Turns your coding agent into a code auditor, and has a second agent check every finding. Works with Claude Code, Codex, OpenCode and more.
- [promptfoo](https://github.com/promptfoo/promptfoo) - Tests chatbots and AI agents for prompt injection, jailbreaks and data leaks.
- [Trail of Bits skills](https://github.com/trailofbits/skills) - Security review and audit skills for Claude Code and Codex.
- [Pi-Bolt](https://github.com/opensec-git/Pi-Bolt) with [pi-settings](https://github.com/edubrunaldi/pi-settings) - A coding agent that runs in your terminal, set up with my own extensions, skills and prompt templates. Pick `pi` for it: it works without a desktop, and you sign in to a model provider with your own account.

## Wordlists and payloads

- [SecLists](https://github.com/danielmiessler/SecLists) - Wordlists for paths, usernames, passwords and more.
- [Assetnote wordlists](https://github.com/assetnote/wordlists) - Web wordlists for dirsearch and ffuf.
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) - Payloads and bypasses for every web bug class.

## References

- [HackTricks](https://github.com/HackTricks-wiki/hacktricks) - Techniques for almost any service you'll run into.
- [InternalAllTheThings](https://github.com/swisskyrepo/InternalAllTheThings) - Active Directory and internal network cheat sheets.
- [GTFOBins](https://gtfobins.org) - Linux programs you can use to escalate privileges.
- [LOLBAS](https://lolbas-project.github.io) - The same idea, for Windows.
- [can-i-take-over-xyz](https://github.com/EdOverflow/can-i-take-over-xyz) - Which services are open to subdomain takeover.
- [bounty-targets-data](https://github.com/arkadiyt/bounty-targets-data) - Bug bounty scopes from the big platforms, updated hourly.

## Places to practice

**Web**

- [PortSwigger Web Security Academy](https://portswigger.net/web-security) - Free lessons and labs from the makers of Burp.
- [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) - A broken web store you run in your own lab.

**Machines**

- [Hack The Box](https://www.hackthebox.com) - Machines to break into, from easy to very hard.
- [TryHackMe](https://tryhackme.com) - Guided rooms, good for starting out.
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) - Learn the Linux command line by playing a game.

**Active Directory**

- [GOAD](https://github.com/Orange-Cyberdefense/GOAD) - A vulnerable Active Directory network you build yourself.

**Cloud**

- [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) - Sets up vulnerable AWS scenarios in your own account.
- [CloudFoxable](https://github.com/BishopFox/cloudfoxable) - AWS challenges to go with CloudFox, in your own account.

**Smart contracts**

- [Ethernaut](https://ethernaut.openzeppelin.com) - Hack one contract per level.
- [Damn Vulnerable DeFi](https://www.damnvulnerabledefi.xyz) - Harder challenges based on DeFi.

## Contributing

Found something broken, or know a tool that belongs here? [CONTRIBUTING.md](CONTRIBUTING.md) shows you how to report it, suggest it or send a fix.

## License

[Apache 2.0](LICENSE). You can use this, change it and share it, for work too. If you share it, keep the [NOTICE](NOTICE) file with it and say what you changed.

The license doesn't cover the Xen name and logo, or the logos and icons of other projects and sites. Those belong to their owners. The tools have their own licenses.

## Xen Cyber Academy

This list gives you the tools. The [Xen Cyber Academy](https://xen.world/academy) shows you what to learn, where to learn it and how to practice it, in order, until you're finding real bugs on real targets. You get feedback on your work the whole way.

**[Get early access](https://xen.world/academy)**
