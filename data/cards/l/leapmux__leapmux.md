# leapmux/leapmux

⭐ 124 · Go · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/leapmux/leapmux) · [官网](https://leapmux.dev) · 组织维护

**在单一工作区并行运行多个 AI 编码代理的多路复用器**

LeapMux 将多个 AI 编码代理与 shell 终端运行在同一个工作区中，为每个代理分配独立的 git worktree 与分支以避免互相覆盖，视图支持平铺或浮动窗口布局，会话跨重启保持附着。架构上由 Go 二进制（Frontend/Hub/Worker 三组件）、SolidJS 前端与 Tauri 桌面壳组成，Frontend↔Worker 流量经端到端加密并由 Hub 中继，Worker 主动外连故可运行于 NAT 后。以桌面应用或服务器构建分发，README 主要覆盖源码构建流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 列出 31 种受支持的编码代理（Claude Code、Codex、Gemini CLI 等）
- 每个代理绑定独立 git worktree 与分支
- Frontend↔Worker 端到端加密（混合后量子 Noise_NK），Worker 可在 NAT 后外连 Hub
- 提供浏览器与 Tauri 桌面应用两种使用形式，含 .dmg/.AppImage/.deb/.msi/.exe 构建

## 适用场景

- 同时运行三四个编码代理时追踪各自的分支归属
- 为多个代理隔离工作树，避免在共享目录中互相覆盖
- 在远程机器上通过加密中继管理本地代理会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: LeapMux runs several coding agents and shell terminals in one workspace.
> L82: - **Worker** — A Go process that keeps its own SQLite database. It connects **outbound** to the Hub, so it can oper
> L83:  - Agents.

## 星数曲线

```mermaid
xychart-beta
    title "leapmux/leapmux 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-01"]
    y-axis "stars" 115 --> 125
    line [116, 118, 116, 119, 120, 121, 122, 124, 124]
```

2026-10-29 116 → 2026-12-01 124（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d1081da643a9` · [字段定义](../../DATASET.md)*
