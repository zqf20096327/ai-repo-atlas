# butterpurse-dot/deepseek-harness-linux

⭐ 26 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/butterpurse-dot/deepseek-harness-linux) · [官网](https://butterpurse-dot.github.io/deepseek-harness-linux/) · 个人维护

**官方 DeepSeek Harness 桌面应用的社区 Linux 打包仓库**

下游社区 fork，为仅发布 macOS/Windows 版的官方 DeepSeek Harness 桌面应用（Electron）增加 Linux 发布目标，提供 x64 与 arm64 的 AppImage、deb、rpm、tar.gz 四种构建及 SHA256 校验文件；AppImage 通过 electron-updater 自动更新，另有 dsh-update 终端更新器。仓库每小时自动同步上游并测试发布，构建未签名，维护方声明无 SLA、属尽力而为的社区维护。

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

- x64/arm64 的 AppImage、deb、rpm、tar.gz 四种安装包与 SHA256SUMS 校验
- AppImage 自动更新及 dsh-update 终端更新器（校验和验证）
- 每小时自动同步上游 release 并自动构建发布
- 捆绑 Node/pnpm/Python 运行时，无需系统安装 Node

## 适用场景

- 在 Linux 上安装运行官方 DeepSeek Harness 桌面应用
- Fedora/RHEL 用户需要 rpm 包安装
- 在 arm64 Linux 设备上使用该桌面应用

## 场景标签

 · 领域:开发工具/桌面应用分发

## 证据(README 行号)

> L17: Community Linux packaging for the official DeepSeek Harness desktop app. This is a downstream fork, not an official
> L19: The upstream desktop app is packaged for macOS and Windows only. This fork adds a Linux release target and publishe
> L76: - The bundled Node, pnpm, and Python runtime, so no system Node installation is required.

## 星数曲线

```mermaid
xychart-beta
    title "butterpurse-dot/deepseek-harness-linux 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 8 --> 28
    line [9, 10, 11, 12, 13, 12, 14, 15, 16, 18, 19, 20, 22, 23, 26, 27, 26, 26]
```

2026-11-30 9 → 2026-12-29 26（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a64e9d96a190` · [字段定义](../../DATASET.md)*
