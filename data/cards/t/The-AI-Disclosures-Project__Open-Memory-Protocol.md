# The-AI-Disclosures-Project/Open-Memory-Protocol

⭐ 75 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [官网](https://openmemoryprotocol.org) · 组织维护

**面向 AI Agent 开发者的跨系统记忆可移植开放协议**

Open Memory Protocol Initiative 制定 OMP 开放协议，用于在不同 AI 系统之间传输与转换 Agent 记忆，实现共享、可互操作的记忆层。仓库承载工作规范（v0.6）、各方提交的提案（Letta/IBM/Cognee 等）、原型代码与治理文档；协议聚焦统一的记忆对象模型、来源格式与交换格式，存储后端与内部架构留给实现方。目标场景首为 coding-agent harness。目前处于 pre-1.0 阶段，尚无参考实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在多个 AI 系统间传输与转换 Agent 记忆的开放协议规范
- 汇集 Letta、IBM、Cognee、Block 等多方提交的提案与原型
- Python loader/validator 与 Cloudflare gateway 等实验性原型
- TSG 治理：lazy consensus + DCO 签署

## 适用场景

- 让有状态 Agent 在不同 coding-agent harness 之间迁移
- 企业更换记忆提供商时无需重新摄取派生记忆对象
- 为开源记忆项目提供共享的对象模型与交换格式

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22: The Open Memory Protocol Initiative (OMPI) is building the Open Memory Protocol (OMP), an open protocol to *transpo
> L26: Pre-1.0, no reference implementation yet. First target: coding-agent harnesses.
> L67: The coding-agent harnesses surveyed (Claude Code, Codex, goose, OpenClaw, Letta Code, and others) all implement mem

## 星数曲线

```mermaid
xychart-beta
    title "The-AI-Disclosures-Project/Open-Memory-Protocol 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 37 --> 78
    line [40, 48, 49, 52, 53, 54, 55, 56, 57, 58, 61, 63, 64, 68, 69, 73, 74, 75, 75]
```

2026-11-23 40 → 2026-12-22 75（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `81f83c56d308` · [字段定义](../../DATASET.md)*
