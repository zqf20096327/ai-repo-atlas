# naimjeem/agent-lens

⭐ 21 · HTML · 推送 2026-12-15 · [GitHub](https://github.com/naimjeem/agent-lens) · 个人维护

**可视化八个 AI 编码 Agent 本地用量与成本的仪表盘**

本地运行的仪表盘，读取 Claude Code、Codex CLI、Gemini CLI、OpenCode、Kimi Code、Cursor、Antigravity、GitHub Copilot 八个编码 Agent 的本地日志/数据库，展示会话数、token 用量、成本估算、缓存命中率、工具调用统计与每日分解；支持按 Agent 过滤、日期范围选择、OpenRouter 实时价格刷新与 .env 逐 Agent 费率覆盖；提供 JSON over HTTP API 供脚本集成。依赖 Node.js（SQLite 支持建议 22+），经 npx 直接运行或源码部署，监听 IPv4 回环地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 8 个 AI 编码 Agent 的本地数据并统一展示
- 成本估算支持 OpenRouter 实时价格与 .env 逐 Agent 费率覆盖
- 缓存命中率与节省额计算、工具调用明细导出
- 提供 10 个 JSON HTTP API 端点供脚本集成

## 适用场景

- 统计我在各编码 Agent 上每天花了多少钱
- 查看哪个模型、哪个工具调用用得最多
- 通过 API 把 Agent 用量数据接入自己的脚本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Local dashboard for visualizing usage across **eight AI coding agents** — sessions, token costs, cache performance, 
> L22: OpenCode and Cursor read SQLite via the optional `better-sqlite3` dependency. If the prebuild fails on your platfor

## 星数曲线

```mermaid
xychart-beta
    title "naimjeem/agent-lens 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4a446788cf8e` · [字段定义](../../DATASET.md)*
