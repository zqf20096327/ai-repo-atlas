# The-AI-Disclosures-Project/Open-Memory-Protocol

⭐ 75 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [官网](https://openmemoryprotocol.org) · 组织维护

**AI agent 记忆互操作开放协议：让记忆跨系统可迁移**

由 AI Disclosures Project 托管、IBM 与 Mozilla 共同召集的开放协议计划，目标是定义一个最薄的传输与转换层，使 agent 记忆可在不同 AI 系统之间搬运，共享存储后端、所有权模型与内部架构留给实现方。仓库内容为工作规范（v0.6）、各方提案（Letta、IBM、Cognee 等）、原型代码与治理文档；Pre-1.0 阶段尚无参考实现，首个目标场景是 coding-agent harness。规范采用 CC BY 4.0 许可，贡献需 DCO 签署，决策由技术指导组按惰性共识与投票规则进行。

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

- 开放协议规范（v0.6），用于在 AI 系统间传输与转换记忆
- 收录 Letta、IBM、Cognee、Block 等多方提案与先行调研文档
- 提供 Cloudflare gateway、Python loader/validator 等原型
- IBM、Mozilla 共同召集，ElevenLabs 等为创始伙伴

## 适用场景

- 将有状态 agent 从一个 coding harness 迁移到另一个
- 企业更换记忆供应商时不需重新摄取派生记忆对象
- 为开源记忆项目提供共享对象模型与交换格式

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: The Open Memory Protocol Initiative (OMPI) is building the Open Memory Protocol (OMP), an open protocol to *transpo
> L66: The coding-agent harnesses surveyed (Claude Code, Codex, goose, OpenClaw, Letta Code, and others) all implement mem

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `350e9bb0aae8` · [字段定义](../../DATASET.md)*
