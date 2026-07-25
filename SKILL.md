---
name: mount-aliyun-oss
description: Mount an Alibaba Cloud OSS bucket as a local drive on macOS, with auto-mount on login. Use whenever the user wants to use OSS as a personal cloud drive, attach an OSS bucket to Finder, or treat object storage like a normal folder. Avoids macFUSE entirely by using rclone's built-in NFS server (`rclone nfsmount`), which is the only sane path on Apple Silicon.
---

# mount-aliyun-oss — OSS as a Finder drive, no macFUSE

Most "mount S3 on Mac" tutorials send users down the macFUSE rabbit hole: kernel extension, sudo prompt, reboot into Recovery, lower SIP, allow third-party KEXT. On Apple Silicon this is **painful and increasingly unreliable**. This skill takes the other path: rclone has an embedded NFS server (`nfsmount`), and macOS already has a native NFS client. No kext, no reboot, no sudo.

The tradeoff: NFS file lock semantics differ slightly from local disk, so this is great for documents, media, archives, photos, datasets — and **bad** for live databases, git working trees, or anything that does heavy random writes. Frame the user's expectations accordingly.

## When to trigger

Use this skill when the user says any of:

- "把我的 OSS 当成网盘用" / "use my OSS as a cloud drive"
- "把这个 bucket 挂到本地" / "mount my bucket as a local folder"
- "我想在 Finder 里看到我的 OSS 文件"
- "open my Aliyun OSS in Finder"
- "set up auto-mount for my object storage on login"

Do **not** use this skill for:

- Just listing or syncing files once (`rclone copy` / `rclone sync` is enough — no mount needed).
- Mounting on Linux servers (use FUSE-based `ossfs` or `rclone mount` there; this skill is macOS-only).
- AWS S3 / R2 / MinIO (the recipe is 95% identical, but the `provider` and endpoint change — adapt by hand or fork the skill).

## Hard rules

1. **Never put real AK/SK into the chat.** Ask the user to edit `~/.config/rclone/rclone.conf` themselves and paste the keys there. If the user pastes a key in chat anyway, finish the work but **remind them at the end to rotate it** in the RAM console — chat history is forever.
2. **Never `brew install --cask macfuse`.** It's tempting because half the internet says to. Don't. Use `nfsmount`.
3. **Never use `--daemon` inside the LaunchAgent.** `launchd` wants to manage the process directly; if rclone forks and exits, launchd thinks it crashed and respawns it forever. `--daemon` is fine for one-off shell mounts, deadly for plists.
4. **Recommend a RAM sub-user with bucket-scoped policy**, not the root account AK/SK. If the key leaks, blast radius = one bucket.

## The recipe

```
  preflight  ──►  write rclone.conf (placeholder)  ──►  USER fills AK/SK
                                                               │
                                                               ▼
                                                  rclone lsd oss:  (smoke test)
                                                               │
                                                               ▼
                                              rclone nfsmount (one-shot, verify)
                                                               │
                                                               ▼
                                              umount  ──►  load LaunchAgent
                                                               │
                                                               ▼
                                              verify mount + read/write
```

### Step 0 — Preflight

```bash
which brew rclone
brew list --cask 2>/dev/null | grep -i fuse  # MUST be empty. If macfuse is installed, warn.
```

If `rclone` is missing:

```bash
brew install rclone
```

After install, **read the brew Caveats output**. On macOS the bottle prints:

> Homebrew's installation does not include the `mount` subcommand on macOS which depends on FUSE, use `nfsmount` instead.

That single line is the entire reason this skill exists. If you forget it and try `rclone mount`, you'll get `unknown command "mount"` and waste 20 minutes Googling. Use `nfsmount`.

### Step 1 — Ask the user for non-secret config

You need exactly two things from the user, both safe to discuss in chat:

- **Bucket name** (e.g. `my-archive-1`)
- **Region endpoint** — common ones:
  - 华东1（杭州）：`oss-cn-hangzhou.aliyuncs.com`
  - 华东2（上海）：`oss-cn-shanghai.aliyuncs.com`
  - 华北2（北京）：`oss-cn-beijing.aliyuncs.com`
  - 华南1（深圳）：`oss-cn-shenzhen.aliyuncs.com`

Do **not** ask for AK/SK in chat. The user fills those into the file directly in step 2.

### Step 2 — Write the rclone config skeleton

```bash
mkdir -p ~/.config/rclone
cat > ~/.config/rclone/rclone.conf <<'EOF'
[oss]
type = s3
provider = Alibaba
env_auth = false
access_key_id = YOUR_ACCESS_KEY_ID
secret_access_key = YOUR_ACCESS_KEY_SECRET
endpoint = oss-cn-hangzhou.aliyuncs.com
acl = private
storage_class = Standard
EOF
chmod 600 ~/.config/rclone/rclone.conf
```

Substitute the endpoint to match the user's region. Then tell the user:

> 打开 `~/.config/rclone/rclone.conf`，把 `YOUR_ACCESS_KEY_ID` 和 `YOUR_ACCESS_KEY_SECRET` 换成你的真实 key，**别发给我**。建议用 RAM 子账号，只授这个 bucket 的读写权限。填好了回我一声。

Wait for explicit confirmation. Do **not** proceed without it.

### Step 3 — Smoke test the credentials

```bash
rclone lsd oss:                    # should list the bucket(s)
rclone ls  oss:<BUCKET> | head     # should list a few objects (or be empty for a fresh bucket)
```

If either command errors with `403`, `SignatureDoesNotMatch`, or `InvalidAccessKeyId`, stop and ask the user to recheck the keys. Don't proceed with a mount that can't authenticate.

### Step 4 — One-shot mount, verify, then unmount

Mount it once interactively to prove the whole chain works **before** you wire up the LaunchAgent. Skipping this step turns debugging into a nightmare: if something is wrong, you want to see the error in the foreground, not buried in launchd logs.

```bash
mkdir -p ~/OSSDrive

rclone nfsmount oss:<BUCKET> ~/OSSDrive \
  --vfs-cache-mode full \
  --vfs-cache-max-size 5G \
  --vfs-cache-max-age 24h \
  --dir-cache-time 1h \
  --log-file ~/.config/rclone/mount.log \
  --log-level INFO \
  --daemon

sleep 2
mount | grep -i ossdrive          # expect: localhost:/oss <bucket> on /Users/<user>/OSSDrive (nfs, ...)
ls ~/OSSDrive                     # expect: top-level "folders" of the bucket

# Read/write smoke test
echo "mount test $(date)" > ~/OSSDrive/_mount_test.txt
cat ~/OSSDrive/_mount_test.txt    # local cache, instant
rm  ~/OSSDrive/_mount_test.txt    # cleanup
```

`--vfs-cache-mode full` is **mandatory**. Without it, editors that save via rename, random-write workloads, and large-file copies all break in subtle ways. With it, writes go to a local cache first and rclone async-uploads to OSS in the background — which is also why a file you just wrote may not appear in the OSS console for a few seconds. **Do not surprise the user with this**; mention it explicitly.

Now unmount cleanly so the LaunchAgent can take over without a "mount point busy" error:

```bash
umount ~/OSSDrive
pkill -f "rclone nfsmount"        # belt-and-braces; --daemon may have left a child
sleep 1
mount | grep -i ossdrive          # should be empty
```

### Step 5 — Write the LaunchAgent

```bash
cat > ~/Library/LaunchAgents/com.user.ossdrive.plist <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.ossdrive</string>

    <key>ProgramArguments</key>
    <array>
        <string>/opt/homebrew/bin/rclone</string>
        <string>nfsmount</string>
        <string>oss:BUCKET_NAME</string>
        <string>/Users/USERNAME/OSSDrive</string>
        <string>--config</string>
        <string>/Users/USERNAME/.config/rclone/rclone.conf</string>
        <string>--vfs-cache-mode</string>
        <string>full</string>
        <string>--vfs-cache-max-size</string>
        <string>5G</string>
        <string>--vfs-cache-max-age</string>
        <string>24h</string>
        <string>--dir-cache-time</string>
        <string>1h</string>
        <string>--log-file</string>
        <string>/Users/USERNAME/.config/rclone/mount.log</string>
        <string>--log-level</string>
        <string>INFO</string>
    </array>

    <key>RunAtLoad</key>
    <true/>

    <key>KeepAlive</key>
    <true/>

    <key>ProcessType</key>
    <string>Background</string>

    <key>StandardOutPath</key>
    <string>/Users/USERNAME/.config/rclone/launchd.out.log</string>

    <key>StandardErrorPath</key>
    <string>/Users/USERNAME/.config/rclone/launchd.err.log</string>

    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
    </dict>
</dict>
</plist>
EOF
```

**Substitute three things by hand** before writing the file:

- `BUCKET_NAME` → the user's bucket
- `USERNAME` → output of `whoami` (do `sed -i '' "s|USERNAME|$(whoami)|g"` after writing if you prefer)
- `/opt/homebrew/bin/rclone` → check with `which rclone`; on Intel Macs it's `/usr/local/bin/rclone`

Critical plist details, all learned the hard way:

- **No `--daemon` flag** in the args. launchd manages the process. Adding `--daemon` makes rclone fork-and-exit, launchd respawns it instantly, infinite loop.
- **`KeepAlive=true`** so the drive comes back if the rclone process dies for any reason.
- **`EnvironmentVariables.PATH`** matters because LaunchAgents do not inherit your shell's PATH. Without this, rclone may fail to find dependent binaries.
- **`ProcessType=Background`** tells macOS this is a long-lived helper, not a foreground app — affects scheduling and energy management.
- Use absolute paths everywhere. `~` does not expand inside plist arrays.

Validate it:

```bash
plutil -lint ~/Library/LaunchAgents/com.user.ossdrive.plist
```

### Step 6 — Load the agent and verify

Use `bootstrap` / `bootout`, **not** the deprecated `load` / `unload`. The modern verbs give real error messages when something goes wrong; the old ones silently swallow failures.

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.ossdrive.plist

sleep 3
launchctl print gui/$(id -u)/com.user.ossdrive | head -5   # expect: state = running
mount | grep -i ossdrive                                    # expect: nfs mount line
ls ~/OSSDrive                                               # expect: bucket contents

# End-to-end r/w proof
echo "auto-mount $(date)" > ~/OSSDrive/_autotest.txt && \
  cat ~/OSSDrive/_autotest.txt && \
  rm ~/OSSDrive/_autotest.txt && \
  echo "rw OK"
```

If `state = running` but `mount` shows nothing, check `~/.config/rclone/launchd.err.log` and `~/.config/rclone/mount.log` — usually it's a path typo, missing `--config`, or the bucket/credentials are wrong.

## Lifecycle commands (give these to the user as the deliverable)

**Pause auto-mount** (e.g. on metered network):

```bash
launchctl bootout gui/$(id -u)/com.user.ossdrive
umount ~/OSSDrive 2>/dev/null
```

**Resume**:

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.ossdrive.plist
```

**Reload after editing config or plist**:

```bash
launchctl bootout    gui/$(id -u)/com.user.ossdrive
launchctl bootstrap  gui/$(id -u) ~/Library/LaunchAgents/com.user.ossdrive.plist
```

**Tail live logs**:

```bash
tail -f ~/.config/rclone/mount.log
```

**Full uninstall**:

```bash
launchctl bootout gui/$(id -u)/com.user.ossdrive
umount ~/OSSDrive 2>/dev/null
rm ~/Library/LaunchAgents/com.user.ossdrive.plist
rm -rf ~/OSSDrive ~/.config/rclone
brew uninstall rclone
```

## Things that will bite you

- **`brew` rclone has no `mount` subcommand on macOS.** Use `nfsmount`. The Caveats output says so but it's easy to miss. If you see `unknown command "mount"`, this is why.
- **macFUSE on Apple Silicon is a trap.** It works *eventually* but requires lowering boot security in Recovery Mode. Skip it. `nfsmount` exists for exactly this reason.
- **Async write-back is invisible to the OSS console.** A file you just wrote sits in `~/Library/Caches/rclone/` for a few seconds before uploading. The user will think the mount is broken. Tell them upfront.
- **Don't use the mount as a git working tree, SQLite database, build output dir, or anything with heavy random writes.** Each small write is a request, requests cost money, and the NFS lock semantics differ from local disk in ways that cause subtle corruption. Cold archive only.
- **Object storage has no real directories.** `mkdir foo` from the mount point does nothing visible in the OSS console until you put a file in it. This is normal; don't try to "fix" it.
- **`launchctl load` is deprecated.** Use `bootstrap` / `bootout`. The old verbs return success even when the agent fails to start.
- **`~` does not expand inside plist `<string>` elements.** Always use the fully expanded absolute path, e.g. `/Users/<username>/OSSDrive` — resolve it with `echo $HOME` rather than hardcoding a name.
- **`KeepAlive=true` means manual `umount` will be undone within seconds** by launchd. To genuinely stop the mount, `bootout` the agent first.
- **Credentials in chat are credentials in conversation history.** If the user pasted AK/SK in chat (or in a file diff that was sent to the model), make rotating them part of the deliverable. Not optional.
- **The 1.0 PiB capacity reported by `df`** is a virtual number rclone fabricates because OSS has no fixed quota. Don't be alarmed; don't surface it as a feature either.

## Files in this skill

- `SKILL.md` — this file. Self-contained recipe; no helper scripts needed.

## Dependencies (explicit)

- macOS 12+ (uses native NFS client)
- Homebrew
- `rclone` ≥ 1.65 (for `nfsmount`; 1.73+ recommended)
- An Aliyun OSS bucket and a RAM user with at least `oss:ListBucket`, `oss:GetObject`, `oss:PutObject`, `oss:DeleteObject` on that bucket
- **No** macFUSE. **No** sudo. **No** reboot.
