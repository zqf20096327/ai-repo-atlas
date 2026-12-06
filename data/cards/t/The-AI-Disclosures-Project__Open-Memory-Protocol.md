# The-AI-Disclosures-Project/Open-Memory-Protocol

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [官网](https://openmemoryprotocol.org) · 组织维护

**AI agent 记忆跨系统传输与共享的开放协议规范**

AI Disclosures Project 托管、IBM 与 Mozilla 共同召集的开放协议制定工作，目标是定义 AI 系统间传输与转换记忆的通用格式。仓库内容为工作规范（v0.6 编辑草案）、各方提案（Letta、IBM、Cognee 等 7 份）、原型代码与治理文档。规范聚焦记忆对象、交换语义、生命周期操作与来源追溯，存储后端与内部架构留给实现方。目前处于 1.0 之前阶段，尚无参考实现，首个目标场景为 coding-agent harness。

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

- 规范定义记忆对象的交换形式、CRUD 生命周期与选择检索语义
- 收录 Letta、IBM、Cognee、Sapience Labs 等 7 份提案及先例调研
- 提供 Python loader/validator、Cloudflare 网关、多系统同步等多个原型
- TSG 治理：懒惰共识 + 多数投票，规范文档采用 CC BY 4.0

## 适用场景

- 为 coding-agent harness 之间迁移有状态 agent 的记忆
- 企业更换记忆提供商时避免重新摄取派生记忆对象
- 为记忆项目提供统一的对象模型与来源追溯格式

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: The Open Memory Protocol Initiative (OMPI) is building an open protocol to *transport* and *convert* memory between
> L26: Pre-1.0, no reference implementation yet. First target: coding-agent harnesses.
> L38: The coding-agent harnesses surveyed (Claude Code, Codex, goose, OpenClaw, Letta Code, and others) all implement mem

## 星数曲线

```mermaid
xychart-beta
    title "The-AI-Disclosures-Project/Open-Memory-Protocol 星数(近 18 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 22 --> 60
    line [25, 26, 31, 33, 35, 36, 37, 39, 40, 48, 49, 52, 53, 54, 55, 56, 57, 57]
```

2026-11-01 25 → 2026-12-06 57（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bb27f4b7714e` · [字段定义](../../DATASET.md)*
