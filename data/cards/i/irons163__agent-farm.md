# irons163/agent-farm

⭐ 13 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/irons163/agent-farm) · 个人维护 · 中文 README

**把本地 AI agent 状态可视化为 2.5D 农场动物的监控面板**

用 Blender 预渲染美术资源构建的本地 2.5D 等距农场面板：自动检测 Claude Code、OpenAI Codex、Cursor、Gemini CLI、Google Antigravity、OpenCode、Ollama 等平台，读取本地会话日志（只读、不上传），把每个 agent 显示为一只农场动物，用动作表示 working/thinking/waiting/error/idle/sleeping 六种状态，最多 12 只上农场。通过 HTTP POST /api/report 可让任意 agent 上报状态。桌面应用免 Node.js 安装；从源码运行需 Node.js 20+（OpenCode 需 22.13+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测多个本地 agent 平台并读取其会话日志
- 任意 agent 可经 POST /api/report 上报状态
- 桌面构建免安装 Node.js 与 Blender，美术预渲染入仓库
- 仅监听 127.0.0.1，远程访问需 token

## 适用场景

- 同时跑多个 coding agent 时一眼看出谁在等确认
- 本地查看各 agent 会话的最近动作与状态
- 把自建 bot 上报到农场统一监控

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: A **Blender-rendered** 2.5D isometric farm where every AI agent on your computer is a farm animal. See at a glance w
> L12: - **Stays on your machine**: it only reads local session logs and uploads nothing.
> L65: |Platform|Reads from (read-only)|Status|

## 星数曲线

```mermaid
xychart-beta
    title "irons163/agent-farm 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-24", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9a97571e5afb` · [字段定义](../../DATASET.md)*
