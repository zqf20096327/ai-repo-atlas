# bd-loser/opencode-bionic

⭐ 51 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/bd-loser/opencode-bionic) · [官网](https://github.com/bd-loser/opencode-bionic#install) · 个人维护

**在 Android/Termux 原生运行 AI 编码代理 opencode 的构建与 apt 源**

为 Android/Termux（Bionic aarch64）重新构建开源终端 AI 编码代理 opencode 的发行仓库：替换 glibc 依赖为 Bionic 补丁版 Bun 运行时与 android-arm64 重建的 opentui，打包为单一自包含 .deb。提供 stable/v1/dev 三个渠道，由每小时 watcher 从上游自动构建发布，经签名 apt 仓库以一条 curl 脚本安装。二进制内嵌 Web UI（PWA），无需 root/proot/chroot；仅构建 arm64-v8a，要求 Android 10 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bionic 原生自包含二进制：无 proot/chroot/root/glibc
- stable/v1/dev 三渠道自动跟随上游，约一小时延迟
- 二进制内嵌离线 Web UI，支持 PWA 添加到主屏
- 通过 install.sh 支持按版本/commit 精确安装并校验 SHA256

## 适用场景

- 在 Android 手机 Termux 里直接使用 AI 编码代理
- 跟踪上游 dev 分支的最新构建
- 在无 glibc 环境下安装 opencode 而不用 proot

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > opencode, the open-source AI coding agent, running
> L134: An open-source, terminal-based AI coding agent — MIT-licensed and
> L143: opencode's TUI runs on opentui, a native Zig library.

## 星数曲线

```mermaid
xychart-beta
    title "bd-loser/opencode-bionic 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-01"]
    y-axis "stars" 28 --> 53
    line [31, 32, 30, 36, 38, 40, 41, 42, 46, 49, 50, 51, 51]
```

2026-10-29 31 → 2026-12-01 51（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `b5ac0e2cbd64` · [字段定义](../../DATASET.md)*
