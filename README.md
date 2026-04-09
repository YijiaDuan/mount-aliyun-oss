# mount-aliyun-oss.skill

> *"花了几十块买的 OSS,吃灰在阿里云控制台里,每次找个文件都要登录→进控制台→点 bucket→翻目录。"*

**把对象存储挂成 Finder 里的一个文件夹,不装 macFUSE,不降 SIP,不要 sudo,不重启。**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![macOS](https://img.shields.io/badge/macOS-12%2B-black.svg)](https://www.apple.com/macos)
[![rclone](https://img.shields.io/badge/rclone-nfsmount-orange.svg)](https://rclone.org/commands/rclone_nfsmount/)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)

&nbsp;

这是一个写给 [Claude Code](https://claude.ai/code) 的 skill。你在对话里说一句"把我的阿里云 OSS 挂到本地",Claude 会照着它的 recipe 一步步:装 rclone → 写 rclone 配置骨架(你手填 AK/SK,不经过对话)→ 连通性测试 → 一次性 nfsmount 验证 → 写 LaunchAgent → 开机自启,并在每一步主动规避那些会让你多花一小时的坑。

⚠️ **这个 skill 故意不碰 macFUSE**。Apple Silicon 上装 macFUSE 要进 Recovery Mode 降低启动安全性、允许第三方内核扩展、重启,越来越不可靠。这个 skill 走 rclone 内置的 NFS 服务器配合 macOS 原生 NFS 客户端,**完全绕开内核扩展**。代价是 NFS 的锁语义和本地盘略有差异——所以这是一块**冷数据归档盘**,不是给你跑 SQLite 和 git 用的。

[安装](#安装) · [使用](#使用) · [它做什么](#它做什么) · [为啥不用-macfuse](#为啥不用-macfuse) · [能干啥不能干啥](#能干啥不能干啥) · [踩坑预警](#踩坑预警) · [English](README_EN.md)

---

## 安装

### Claude Code

> **提示**:Claude Code 从 `~/.claude/skills/` (全局)或当前 git 仓库根目录的 `.claude/skills/` (项目级)自动加载 skill。克隆到哪个位置,它就在哪个范围生效。

```bash
# 全局安装(所有项目都能用)—— 推荐
git clone https://github.com/YijiaDuan/mount-aliyun-oss \
  ~/.claude/skills/mount-aliyun-oss

# 或只装到当前项目
mkdir -p .claude/skills
git clone https://github.com/YijiaDuan/mount-aliyun-oss \
  .claude/skills/mount-aliyun-oss
```

装完什么都不用改,直接去跟 Claude Code 说话就行。

### 运行时依赖(skill 会自动帮你装)

- **macOS 12+**(用到的是系统自带的 NFS 客户端)
- **Homebrew**(必须已存在,skill 不会帮你装 brew)
- **rclone ≥ 1.65**(skill 会调 `brew install rclone`)
- **一个阿里云 OSS bucket** + 一对 **RAM 子账号**的 AccessKey(**别用主账号 AK/SK**)

**不需要** macFUSE、不需要 sudo、不需要重启。

---

## 使用

在 Claude Code 对话框里随便说一句:

```
把我买的阿里云 OSS 挂到本地,我想当网盘用
```

或者任意等价的自然语言描述:

- "我 bucket 是 `my-photos`,华东1,帮我挂到 `~/OSSDrive`"
- "OSS 开机自动挂载"
- "mount my Aliyun OSS bucket to Finder"
- "给我的对象存储配个 LaunchAgent,登录自动挂"

Claude 会自动匹配到这个 skill 并开始执行。整个过程需要你参与两次:

1. **提供 bucket 名和 region**(对话里直接说,没有秘密)
2. **把 AK/SK 写进 `~/.config/rclone/rclone.conf`** —— skill 会明确要求你**自己填**,不要在对话里发给 Claude

其它都由 skill 全自动完成。

---

## 它做什么

```
preflight  ─►  写 rclone.conf 骨架  ─►  USER 手填 AK/SK
                                              │
                                              ▼
                                        rclone lsd oss:  (连通性)
                                              │
                                              ▼
                                  rclone nfsmount (一次性验证)
                                              │
                                              ▼
                                  umount  ─►  装 LaunchAgent
                                              │
                                              ▼
                                    bootstrap + 读写验证 + 交付
```

每一步都有可复制粘贴的命令,每一步都有断言(mount 点是否存在、NFS 类型是否正确、能不能读回刚写的文件、LaunchAgent 是不是在 `state = running`),**不靠猜**。

交付给你的最终产物:

| 产物 | 位置 |
| --- | --- |
| rclone 配置 | `~/.config/rclone/rclone.conf` (chmod 600) |
| 挂载点 | `~/OSSDrive` (可在对话里改) |
| 开机自启 agent | `~/Library/LaunchAgents/com.user.ossdrive.plist` |
| 异步写回缓存 | `~/Library/Caches/rclone/` (上限 5G,可调) |
| 挂载日志 | `~/.config/rclone/mount.log` |
| launchd stdout/stderr | `~/.config/rclone/launchd.{out,err}.log` |

---

## 为啥不用 macFUSE

| | macFUSE + `rclone mount` | 本 skill(`rclone nfsmount`) |
| --- | --- | --- |
| 内核扩展 | ✗ 需要 | ✓ 不需要 |
| sudo 密码 | ✗ 需要 | ✓ 不需要 |
| Recovery Mode 降低启动安全性 | ✗ Apple Silicon 需要 | ✓ 不需要 |
| 重启 | ✗ 至少一次 | ✓ 不需要 |
| 系统升级后能否继续用 | 看 macFUSE 发版速度 | 系统自带 NFS,不受影响 |
| 安装步骤数 | 7+ | 3 |
| macOS 端依赖 | macFUSE + rclone | **只要 rclone** |
| 非 root 写入缓存模式 | 支持 | 支持 |

tradeoff 只有一个:**NFS 文件锁语义**和本地盘略有差异,所以 SQLite、git working tree、构建产物目录这类高频随机写场景不建议用(下文会细说)。对于归档和日常存取,完全感知不到差别。

---

## 能干啥不能干啥

| 适合 ✅ | 不适合 ❌ |
| --- | --- |
| 归档老照片原图 / RAW / 视频 | SQLite / DuckDB 数据库文件 |
| 大文件备份(dmg、iso、模型权重) | git 工作目录 / `.git` 目录 |
| 共享素材库(字体、PSD、Figma 导出) | 构建产物目录(`dist/`, `build/`, `node_modules/`) |
| 偶尔访问的冷数据 | IDE 工作区 / 频繁保存的项目 |
| 把 Mac 硬盘腾空 | 任何涉及大量小文件随机写的场景 |
| 在多台 Mac 之间共享一个"云文件夹" | 作为 Time Machine 备份目标 |

原则:**OSS 按请求次数收费,一次 ls 是一次请求,一次保存是一次或多次 PUT**。挂载盘里跑 `npm install` 或者编辑一个活跃的 git 仓库,每秒都在产生请求,账单会让你第二天就主动卸载。

---

## 踩坑预警

都是 skill 里的 "Things that will bite you" 章节精选:

- **Homebrew 装的 rclone 在 macOS 上没有 `mount` 子命令**。你必须用 `nfsmount`。这是 brew 的 `Caveats` 里明写的一行,99% 的人看不到,然后在 Google 上浪费半小时。
- **`launchctl load` 已被弃用**。用 `bootstrap` / `bootout`。老命令会把 LaunchAgent 启动失败**静默吞掉**,你会以为成功了其实根本没跑。
- **LaunchAgent 里的 `ProgramArguments` 永远不能带 `--daemon`**。rclone fork 后退出,launchd 判定为"进程死亡"立刻重启,无限循环。
- **`~` 在 plist 的 `<string>` 里不会被展开**。必须全部写成 `/Users/你的用户名/...` 绝对路径。
- **`--vfs-cache-mode full` 是前提不是优化**。没这个,编辑器的原子保存、大文件随机写、rename-then-write 全都会以诡异的方式失败。
- **写入是异步的**。你刚保存的文件本地能读、Finder 能看见,但 OSS 控制台可能几秒到几十秒后才显示。这不是 bug,这是 rclone 的写回缓存。
- **`KeepAlive = true` 意味着手动 `umount` 会被 launchd 几秒内撤销**。真要彻底卸掉,先 `bootout` agent 再 umount。
- **对象存储没有"空目录"这回事**。`mkdir foo` 在 OSS 控制台里不会出现,直到你往里放文件。别试图"修复"这个,它是对象存储的本质。
- **AK/SK 的"泄露半径" = 对应 RAM 用户授权的全部 bucket**。永远用子账号,永远把权限收到单个 bucket。一次意外 `git add` 到仓库里就 game over。
- **df 会显示 1.0 PiB 容量**。这是 rclone 编出来骗 macOS 的虚拟值,OSS 没有固定配额,别慌也别炫耀。

完整清单在 [SKILL.md](SKILL.md) 的最后一节。

---

## 项目结构

```
mount-aliyun-oss/
├── SKILL.md       # skill 本体,Claude Code 实际读取和执行的文件
├── README.md      # 你正在看的这个
├── README_EN.md   # English version
└── LICENSE        # MIT
```

没有 `prompts/` `tools/` `exes/` 这些子目录——这个 skill 用纯 shell 命令就能完成,硬造子目录只是装样子。SKILL.md 自包含。

---

## 生命周期命令速查

skill 在完成安装后会把这些命令交付给你,单独贴一份在 README 方便未来查:

```bash
# 暂停自动挂载
launchctl bootout gui/$(id -u)/com.user.ossdrive
umount ~/OSSDrive 2>/dev/null

# 恢复
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.ossdrive.plist

# 改完配置重载
launchctl bootout   gui/$(id -u)/com.user.ossdrive
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.user.ossdrive.plist

# 看实时日志
tail -f ~/.config/rclone/mount.log

# 彻底卸载
launchctl bootout gui/$(id -u)/com.user.ossdrive
umount ~/OSSDrive 2>/dev/null
rm ~/Library/LaunchAgents/com.user.ossdrive.plist
rm -rf ~/OSSDrive ~/.config/rclone
brew uninstall rclone
```

---

## FAQ

**Q: 我不用 Claude Code,能用这个 skill 吗?**
A: SKILL.md 就是一份可读性极强的 runbook,你照着一步步手动跑也完全没问题。skill 的价值不在"自动化",在于**它把一整套踩过的坑沉淀成了可复制的流程**。

**Q: 能挂 AWS S3 / Cloudflare R2 / MinIO 吗?**
A: 95% 的 recipe 一样,改 `provider` 和 `endpoint` 即可。但本 skill 只在阿里云 OSS 上经过端到端验证,其他服务商请自己 fork 改造。

**Q: Linux 上能用吗?**
A: 不行。Linux 上挂 OSS 用 FUSE 版的 `rclone mount` 或阿里云官方的 `ossfs`,思路完全不同。这个 skill 只针对 macOS(因为 macOS 的内核扩展体验越来越糟,才有了走 NFS 这条侧路的价值)。

**Q: 为什么是 `nfsmount` 而不是 `serve nfs` + 手动 mount?**
A: `nfsmount` 内部做的就是这两件事的封装,还帮你处理了端口协商、mount 点权限、进程清理。能用封装的就别自己拼。

**Q: 我想改挂载点路径(不想用 `~/OSSDrive`)**
A: 告诉 Claude 你想挂到哪,它会在生成 rclone 命令和 LaunchAgent plist 时自动替换。

---

## License

[MIT](LICENSE) © Yijia Duan

---

## 致谢

README 的结构和观感借鉴了 [**therealXiaomanChu/ex-skill**](https://github.com/therealXiaomanChu/ex-skill)(把前任蒸馏成 AI Skill,3.9k★)—— 一个把 skill 作为**情感产品**来打磨的高星项目,它让我意识到 SKILL.md 是给 AI 看的,README 是给人看的,两者的目标受众不同,文风也应该不同。这个 repo 的技术内容是原创的,但叙事节奏照着它的骨架走。
