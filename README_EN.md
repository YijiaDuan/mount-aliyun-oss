# mount-aliyun-oss.skill

> *"I paid for this OSS bucket and it just sits there in the Aliyun console — every time I need a file I have to log in, click through, and hunt for it."*

**Mount Alibaba Cloud OSS as a Finder folder on macOS — no macFUSE, no lowered SIP, no sudo, no reboot.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![macOS](https://img.shields.io/badge/macOS-12%2B-black.svg)](https://www.apple.com/macos)
[![rclone](https://img.shields.io/badge/rclone-nfsmount-orange.svg)](https://rclone.org/commands/rclone_nfsmount/)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)

&nbsp;

A skill for [Claude Code](https://claude.ai/code). Tell Claude *"mount my Aliyun OSS bucket as a local drive"* and it will walk the full recipe: install rclone → write an rclone config skeleton (you fill in the AK/SK yourself, out-of-band) → smoke-test credentials → one-shot `nfsmount` verification → write a LaunchAgent → auto-mount on login. Every step has an assertion, every known pitfall has a guardrail.

⚠️ **This skill deliberately avoids macFUSE.** On Apple Silicon, macFUSE requires booting into Recovery Mode, lowering boot security, allowing third-party kernel extensions, and rebooting — and that whole dance gets more fragile with every macOS release. This skill uses rclone's embedded NFS server (`rclone nfsmount`) together with the NFS client that already ships with macOS, so it **never touches a kernel extension**. The tradeoff is that NFS lock semantics differ slightly from a local disk, so this mount is meant as a **cold archive drive**, not as a workspace for SQLite or git.

[Install](#install) · [Usage](#usage) · [What it does](#what-it-does) · [Why not macFUSE](#why-not-macfuse) · [Good fit / bad fit](#good-fit--bad-fit) · [Pitfalls](#pitfalls) · [中文](README.md)

---

## Install

### Claude Code

> Claude Code auto-loads skills from `~/.claude/skills/` (global) or `.claude/skills/` under the current git repo root (project-scoped). Clone into the one that matches your desired scope.

```bash
# Global (recommended)
git clone https://github.com/YijiaDuan/mount-aliyun-oss \
  ~/.claude/skills/mount-aliyun-oss

# Or project-scoped
mkdir -p .claude/skills
git clone https://github.com/YijiaDuan/mount-aliyun-oss \
  .claude/skills/mount-aliyun-oss
```

Nothing else to configure. Open Claude Code and start talking to it.

### Runtime dependencies (the skill handles installation)

- **macOS 12+** (uses the NFS client that ships with the OS)
- **Homebrew** (the skill will not install brew for you)
- **rclone ≥ 1.65** (the skill runs `brew install rclone`)
- **An Aliyun OSS bucket** plus a **RAM sub-user AccessKey pair** — *never* use your root account credentials

**No** macFUSE. **No** sudo. **No** reboot.

---

## Usage

Just say it in natural language:

```
Mount my Aliyun OSS bucket to ~/OSSDrive and set up auto-mount on login
```

Any of these (and many equivalents) will trigger the skill:

- "I bought an OSS bucket and want to use it as a personal cloud drive"
- "My bucket is `my-photos` in cn-hangzhou — mount it"
- "Set up auto-mount for my object storage"
- "把我的阿里云 OSS 挂到本地"

You'll be asked for two things along the way:

1. **Bucket name and region** — safe to share in chat.
2. **Write your AK/SK into `~/.config/rclone/rclone.conf`** — the skill will explicitly instruct you to do this yourself in your own editor, *not* paste the keys into the chat.

Everything else is automated.

---

## What it does

```
preflight  ─►  write rclone.conf skeleton  ─►  USER fills in AK/SK
                                                       │
                                                       ▼
                                              rclone lsd oss:  (smoke test)
                                                       │
                                                       ▼
                                       rclone nfsmount (one-shot verification)
                                                       │
                                                       ▼
                                       umount  ─►  install LaunchAgent
                                                       │
                                                       ▼
                                       bootstrap + r/w verification + handover
```

Every step has a copy-pasteable command, and every step has an assertion — mount point exists, `mount` reports NFS type, reading back a file we just wrote works, `launchctl print` shows `state = running`. **Nothing is assumed.**

What you end up with:

| Artifact | Path |
| --- | --- |
| rclone config | `~/.config/rclone/rclone.conf` (chmod 600) |
| Mount point | `~/OSSDrive` (customizable) |
| Auto-mount agent | `~/Library/LaunchAgents/com.user.ossdrive.plist` |
| Async write-back cache | `~/Library/Caches/rclone/` (5G cap, tunable) |
| Mount log | `~/.config/rclone/mount.log` |
| launchd stdout/stderr | `~/.config/rclone/launchd.{out,err}.log` |

---

## Why not macFUSE

| | macFUSE + `rclone mount` | This skill (`rclone nfsmount`) |
| --- | --- | --- |
| Kernel extension | ✗ Required | ✓ None |
| sudo password | ✗ Required | ✓ None |
| Recovery Mode + lowered boot security | ✗ Apple Silicon requires it | ✓ Not needed |
| Reboot | ✗ At least once | ✓ Not needed |
| Survives macOS upgrades | Depends on macFUSE's release pace | NFS ships with the OS |
| Install steps | 7+ | 3 |
| macOS-side dependencies | macFUSE + rclone | **Just rclone** |
| Write-back cache for non-root users | Supported | Supported |

The only tradeoff: **NFS file locking** differs slightly from a local disk, so SQLite, git working trees, and build output directories aren't a good fit (details below). For archival and everyday file access, you can't tell the difference.

---

## Good fit / bad fit

| Use it for ✅ | Don't use it for ❌ |
| --- | --- |
| Archiving old photos / RAWs / video | SQLite / DuckDB database files |
| Large file backups (dmg, iso, model weights) | git working trees / `.git` directories |
| Shared asset libraries (fonts, PSDs, Figma exports) | Build output (`dist/`, `build/`, `node_modules/`) |
| Cold data you access occasionally | IDE workspaces / actively-edited projects |
| Freeing up local disk space | Any high-frequency random-write workload |
| Sharing a "cloud folder" across multiple Macs | Time Machine backup destination |

Rule of thumb: **OSS charges per request**. An `ls` is a request, a save is one or more PUTs. Running `npm install` inside the mount, or editing a busy git repo, generates requests every second — your bill the next morning will motivate you to unmount it yourself.

---

## Pitfalls

Highlights from the "Things that will bite you" section of SKILL.md:

- **Homebrew's rclone has no `mount` subcommand on macOS.** You must use `nfsmount`. This is in the brew Caveats output but 99% of users miss it and then lose half an hour to Google.
- **`launchctl load` is deprecated.** Use `bootstrap` / `bootout`. The old verbs **silently swallow** agent start failures — you think it worked, but nothing's running.
- **Never put `--daemon` in the plist's `ProgramArguments`.** rclone forks and exits, launchd sees a dead process, respawns it instantly, infinite loop.
- **`~` does not expand inside plist `<string>` elements.** Every path must be absolute: `/Users/yourname/...`.
- **`--vfs-cache-mode full` is a prerequisite, not an optimization.** Without it, atomic editor saves, large random writes, and rename-then-write all break in subtle ways.
- **Writes are asynchronous.** A file you just saved is readable locally and visible in Finder, but may take a few seconds to appear in the OSS console. Not a bug — the local write-back cache is doing its job.
- **`KeepAlive = true` means manual `umount` gets reverted by launchd within seconds.** To really stop the mount, `bootout` the agent first.
- **Object storage has no real "empty directory".** `mkdir foo` from the mount point produces nothing visible in the OSS console until you put a file in it. Don't try to "fix" this; it's object storage's nature.
- **An AK/SK leaks to the blast radius of everything that RAM user is authorized for.** Always use a sub-user. Always scope to a single bucket. One accidental `git add` to a repo and it's game over.
- **`df` reports 1.0 PiB of capacity.** That's a virtual number rclone fabricates to satisfy macOS; OSS has no fixed quota. Don't panic, don't brag.

Full list at the bottom of [SKILL.md](SKILL.md).

---

## Project layout

```
mount-aliyun-oss/
├── SKILL.md       # the actual skill — this is what Claude Code reads
├── README.md      # Chinese README (primary audience)
├── README_EN.md   # this file
└── LICENSE        # MIT
```

No `prompts/`, `tools/`, or `exes/` subdirectories — this skill is pure shell, and manufacturing fake structure would be dishonest. SKILL.md is self-contained.

---

## Lifecycle quick reference

The skill hands these commands to you at the end of installation. They're here too for convenience:

```bash
# Pause auto-mount
launchctl bootout gui/$(id -u)/com.user.ossdrive
umount ~/OSSDrive 2>/dev/null

# Resume
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.ossdrive.plist

# Reload after editing config or plist
launchctl bootout   gui/$(id -u)/com.user.ossdrive
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.ossdrive.plist

# Tail live logs
tail -f ~/.config/rclone/mount.log

# Full uninstall
launchctl bootout gui/$(id -u)/com.user.ossdrive
umount ~/OSSDrive 2>/dev/null
rm ~/Library/LaunchAgents/com.user.ossdrive.plist
rm -rf ~/OSSDrive ~/.config/rclone
brew uninstall rclone
```

---

## FAQ

**Q: Can I use this without Claude Code?**
A: SKILL.md is a highly readable runbook — you can follow it by hand just fine. The value isn't the automation per se; it's that every landmine we stepped on has been distilled into a reproducible, annotated procedure.

**Q: Does this work for AWS S3 / Cloudflare R2 / MinIO?**
A: The recipe is 95% identical — only the `provider` and `endpoint` change. But this skill is end-to-end validated only on Aliyun OSS. Fork and adapt for other providers.

**Q: Can I use it on Linux?**
A: No. On Linux, use FUSE-based `rclone mount` or Aliyun's official `ossfs` — the approach is completely different. This skill is macOS-only precisely because the macOS kernel-extension story keeps getting worse, which is what makes the NFS detour worthwhile.

**Q: Why `nfsmount` and not `rclone serve nfs` + manual `mount_nfs`?**
A: `nfsmount` is exactly that pair, wrapped. It also handles port negotiation, mount-point permissions, and process cleanup for you. Always prefer the wrapper.

**Q: I want to change the mount point (not `~/OSSDrive`).**
A: Tell Claude where you want it; it substitutes the path into both the rclone command and the LaunchAgent plist.

---

## License

[MIT](LICENSE) © Yijia Duan

---

## Credits

The README structure and tone are adapted from [**therealXiaomanChu/ex-skill**](https://github.com/therealXiaomanChu/ex-skill) — a 3.9k★ project that treats a Claude skill as an emotional product. It drove home the lesson that SKILL.md is written for an AI while README.md is written for a human, and the two deserve different voices. The technical content of this repo is original, but the narrative skeleton follows its lead.
