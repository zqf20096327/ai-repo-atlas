# nornzach/oh-my-pi-gui

⭐ 223 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/nornzach/oh-my-pi-gui) · [官网](https://nornzach.github.io/oh-my-pi-gui/) · 个人维护 · 中文 README

**omp 编码 Agent 的桌面 GUI：并行会话与用量管理**

基于 Electron/React 的桌面应用，为 omp 编码 Agent 提供图形界面：多标签并行会话（各自独立 sidecar 与 Git worktree）、分屏对比、diff 与工具调用的结构化渲染、内置终端与浏览器视图、MCP 服务器管理、模型/Provider 管理、本地用量统计与成本核算、定时任务与 Agent Hub。DMG/NSIS/便携包内置 Agent 运行时，无需单独安装 omp/Bun/Node；与 TUI 共享 ~/.omp 配置与会话。支持中/英/俄界面，覆盖 macOS/Windows/Linux。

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

- 并行会话标签，各带独立 sidecar 与 Git worktree
- 从兼容 OpenAI/Anthropic 端点拉取模型列表并管理 Provider
- 本地统计面板：请求、token、成本、缓存与速度
- 内置终端与浏览器视图，可查看或接管 Agent 操作

## 适用场景

- 同时运行多个编码 Agent 会话并分屏对比
- 集中管理模型 Provider、角色分配与 MCP 服务器
- 查看本地 token 用量与成本统计
- 把重复请求设为定时任务并获取报告

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: Built on omp, this Electron desktop app bundles its own agent: **users of the DMG, NSIS, and portable packages do n
> L46: |**Providers**|Sign in, add/edit/remove custom providers, and fetch a model list from compatible OpenAI or Anthropi

## 星数曲线

```mermaid
xychart-beta
    title "nornzach/oh-my-pi-gui 星数(近 25 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 79 --> 236
    line [92, 140, 149, 154, 156, 162, 167, 173, 174, 175, 179, 181, 185, 187, 189, 194, 197, 203, 205, 206, 207, 211, 215, 221, 223]
```

2026-11-06 92 → 2026-12-06 223（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `88bf4cc095ba` · [字段定义](../../DATASET.md)*
