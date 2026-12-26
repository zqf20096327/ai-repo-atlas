# XXX1694/usta

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/XXX1694/usta) · [官网](https://github.com/XXX1694/usta/releases/latest) · 个人维护

**围绕 Claude Code 的本地多 Agent 开发环境桌面端**

Rust + GPUI 编写的 macOS 原生桌面应用，面向同时驱动多个 Claude Code 会话的开发者。核心机制是嵌入终端运行用户自己的 Claude Code CLI，通过 hooks、状态行、transcript 与 git 监视 Agent，围绕其提供跨项目会话总览、白话活动流、git 审查、设备实时预览、确定性检查与内置 MCP 服务器。应用本身不付费、不替代 Agent，模型非必需的功能可离线运行。提供 dmg 安装包，也可从源码 cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨项目会话总览，按 Needs you / Working / Ready for review / Idle 排序
- 通过 Claude Code hooks、状态行与 transcript 监视 Agent，不代为输入
- 内置 MCP 服务器：设备、网页、检查与场景作为 Agent 工具
- iOS Simulator / Android 模拟器 / 网页作为可交互实时预览

## 适用场景

- 同时管理多个项目里的 Claude Code Agent 会话
- 对 Agent 产生的改动做 git 审查、暂存与提交
- 在多台模拟器上回放 Agent 验证过的设备场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A native, GPU-accelerated agentic development environment built around your own Claude Code.
> L16: *Usta* is Kazakh for a master craftsman. It does not replace your agent. The brain is your real, interactive Claude

## 星数曲线

```mermaid
xychart-beta
    title "XXX1694/usta 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-24 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0e0b95086d8e` · [字段定义](../../DATASET.md)*
