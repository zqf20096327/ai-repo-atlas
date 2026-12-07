# WingedGuardian/GENesis-AGI

⭐ 105 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/WingedGuardian/GENesis-AGI) · [官网](https://discord.com/invite/Zkc3XMQpJX) · 个人维护

**个人持久化自主 agent 认知架构：记忆、学习与挣得式自治**

以 Claude Code 为推理引擎的开源认知架构：用户 clone 后在自己的实例上运行持久化个人 agent。核心机制包括自主认知循环（双 ego 自主提出任务）、四层记忆（SQLite 全文检索、Qdrant 向量、FalkorDB 图）、从交互结果中提取过程并按置信度存储的闭环学习、以及按动作类别授予且可撤销的挣得式自治。150+ MCP 工具覆盖浏览器自动化、研究、内容创作等。依赖 LLM 云 API，不支持离线；安装在 Linux 容器内。作者自述并非真正的 AGI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150+ MCP 工具开箱即用（浏览器自动化、研究、内容创作、基础设施监控）
- 四层记忆融合三个存储：SQLite 全文检索 + Qdrant 向量 + FalkorDB 图
- 闭环学习：结果分类、因果归因、过程提取与置信度跟踪
- 按动作类别的挣得式自治，可一键撤销

## 适用场景

- 运行一个跨会话保持记忆的个人 agent
- 让 agent 在空闲时段自主研究与监控并汇报
- 管理自己对 agent 外部行动的分级授权

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L35: - A new kind of model. Reasoning runs on Claude Code and routed LLM providers. Genesis is the orchestration around 
> L82: Genesis is a cognitive architecture that makes the AGI claim out loud and backs it up with open-source code you can
> L68: - **A big capability layer.** 150+ MCP tools out of the box: browser automation, an outreach pipeline, research, co

## 星数曲线

```mermaid
xychart-beta
    title "WingedGuardian/GENesis-AGI 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-20", "2026-11-30", "2026-12-07"]
    y-axis "stars" 98 --> 106
    line [99, 100, 103, 102, 103, 105, 105]
```

2026-11-07 99 → 2026-12-07 105（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e20652a9d408` · [字段定义](../../DATASET.md)*
