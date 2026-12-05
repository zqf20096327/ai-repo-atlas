# nornzach/oh-my-pi-gui

⭐ 221 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**为 omp 编码 Agent 提供桌面 GUI：并行会话、工具调用与用量统计**

基于 Electron + React 的 omp 编码 Agent 桌面客户端：支持多标签并行会话（各自 Git worktree）、分屏对比、diff/工具调用的可视化渲染、模型与 Provider 管理（OAuth/API key、自定义端点拉取模型列表）、本地用量统计面板、MCP 服务器管理、定时任务、SSH 配置与语音输入。DMG/NSIS/便携包内置 omp Agent，无需单独安装 omp/Bun/Node，与 TUI 共享 ~/.omp 配置与会话；Git/OpenSSH/MCP 等外部工具需另行配置。提供 macOS/Windows/Linux 版本。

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

- 并行会话标签，各会话独立 sidecar 与 Git worktree
- Provider 管理：可从兼容 OpenAI/Anthropic 端点拉取模型列表
- 本地统计仪表盘：请求、token、成本、缓存与速度
- 内置 Agent 免单独安装 omp/Bun/Node，与 TUI 共享配置

## 适用场景

- 在图形界面同时管理多个编码 Agent 会话
- 可视审查 Agent 的 diff 与工具调用过程
- 统计各 Provider 的 token 用量与成本

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: **A desktop home for parallel coding agents.**
> L19: Built on omp, this Electron desktop app bundles its own agent: **users of the DMG, NSIS, and portable packages do n

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 80 --> 233
    line [121, 92, 140, 149, 154, 156, 162, 167, 173, 174, 175, 179, 181, 185, 187, 189, 194, 197, 203, 205, 206, 207, 211, 215, 221]
```

2026-11-02 121 → 2026-12-05 221（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6068f6f2e342` · [字段定义](../../DATASET.md)*
