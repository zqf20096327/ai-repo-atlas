# PxA-Labs/AutoMaintainer

⭐ 30 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/PxA-Labs/AutoMaintainer) · [官网](https://auto-maintainer.vercel.app) · 组织维护

**在 GitHub 仓库内自主把 issue 变成已评审 PR 的多智能体流水线**

AutoMaintainer 用 LangGraph 编排五个 agent（Architect、Visionary、Reviewer/PM、Implementer、Maintainer），对 GitHub 仓库的 issue 进行决策、改文件、开 PR 并自评审；默认人工合并，也可配置为 CI 通过才合并或自动合并，且要求触发者有写权限。后端为 FastAPI + Celery + Redis，状态与日志存 Supabase，前端为 Next.js 仪表盘与 Web IDE。模型默认 Groq 上的 Llama 3.3 70B，70B 调用失败会静默回退到 Llama 3.1 8B。可选组件包括 ADK Reviewer、pgvector 代码检索和沙箱验证，均默认关闭。README 未公布任何实测成功率或延迟数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五 agent LangGraph 流水线，含重试循环与信任门控合并策略
- 目标 issue 模式支持通过标签触发运行
- 提示注入加固：不可信仓库内容放入分隔块并配红队测试
- 提供 Python SDK、仪表盘、Web IDE 与 OpenTelemetry 可观测性

## 适用场景

- 给仓库 issue 加标签让 agent 自动产出 PR 供人工审查
- 配合 Supabase 仪表盘查看运行日志与历史
- 用 30 个合成任务和 24 个端到端任务在本地跑 agent 评测

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: AutoMaintainer runs a pipeline of LLM agents against a GitHub repository. The
> L25: The model is **Llama 3.3 70B on Groq**. On the main (GitNexus tool) path, a
> L55: - **Five-agent LangGraph pipeline** (`backend/automaintainer/_runtime/agents.py`): Architect, Visionary, Reviewer/P

## 星数曲线

```mermaid
xychart-beta
    title "PxA-Labs/AutoMaintainer 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-07", "2026-12-18", "2026-12-24"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-25 27 → 2026-12-24 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2c18b104fcc7` · [字段定义](../../DATASET.md)*
