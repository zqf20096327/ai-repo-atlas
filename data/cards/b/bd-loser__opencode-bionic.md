# bd-loser/opencode-bionic

⭐ 62 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/bd-loser/opencode-bionic) · [官网](https://github.com/bd-loser/opencode-bionic#install) · 个人维护

**在 Android/Termux 上原生运行 opencode AI 编码代理的打包仓库**

为 Android（Bionic aarch64）重新构建开源终端 AI 编码代理 opencode 的分发仓库：上游仅提供 glibc 二进制，此项目通过修补 Bun 运行时、重编 opentui 为 android-arm64 原生库，产出单个自包含 .deb，经签名 APT 仓库分发 stable/v1/dev 三个渠道，由上游发布自动触发构建（约 1 小时内跟进）。无需 root/proot/chroot，最低 Android 10；stable 与 v1 内嵌 Web UI，可离线通过浏览器作为 PWA 使用。同一仓库还分发 Camoufox 与 Obscura Termux 两个软件包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 root/proot/glibc，单个自包含二进制在 Termux 原生运行
- 签名 APT 仓库三渠道（stable/v1/dev），每小时自动跟进上游发布
- 内嵌 Web UI，可离线以 PWA 方式在设备浏览器使用
- 通过 Bionic 修补的 Bun 与 android-arm64 重编的 opentui 实现兼容

## 适用场景

- 在 Android 手机 Termux 里运行终端 AI 编码代理写代码
- 不付费用也能通过免费模型开始使用
- 需要固定或安装特定历史版本时用 install.sh 指定版本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L134: An open-source, terminal-based AI coding agent — MIT-licensed and
> L151: - **this repo** — patch delta, version pins, release pipeline: one command
> L176:  Root? 32-bit? Minimum Android?

## 星数曲线

```mermaid
xychart-beta
    title "bd-loser/opencode-bionic 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 38 --> 64
    line [40, 41, 42, 46, 49, 50, 51, 52, 53, 55, 57, 59, 60, 61, 62]
```

2026-11-18 40 → 2026-12-17 62（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8fc558f6fa51` · [字段定义](../../DATASET.md)*
