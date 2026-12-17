# The-AI-Disclosures-Project/Open-Memory-Protocol

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [官网](https://openmemoryprotocol.org) · 组织维护

**面向 AI agent 的开放记忆互操作协议（规范仓库）**

Open Memory Protocol Initiative 维护 OMP 工作规范：定义在不同 AI 系统间传输与转换 agent 记忆的开放协议，目标是共享、可互操作的记忆层。仓库内容为规范文档（SPEC.md、runtime v0.1 草案）、各家提交的提案（Letta、IBM、Cognee 等）、原型代码与治理文档，由 AI Disclosures Project 托管、IBM 与 Mozilla 共同召集。当前处于 1.0 之前阶段，尚无参考实现，首个目标是 coding-agent harness。许可为规范文档 CC BY 4.0。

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

- 开放协议定义 agent 记忆的交换与来源（provenance）格式
- 收录 Letta、IBM、Cognee 等 7 份提案与多份背景调研文档
- 提供 Cloudflare 网关示例、Python loader/validator 等原型
- 由技术指导委员会治理，贡献需 DCO 签署

## 适用场景

- 为 coding-agent 之间迁移有状态 agent 的记忆数据
- 企业更换记忆提供商时避免重新摄取派生记忆对象
- 为记忆类开源项目寻找共享的对象模型与交换格式

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: The Open Memory Protocol Initiative (OMPI) is building the Open Memory Protocol (OMP), an open protocol to *transpo
> L35: Pre-1.0, no reference implementation yet. First target: coding-agent harnesses.
> L75: The coding-agent harnesses surveyed (Claude Code, Codex, goose, OpenClaw, Letta Code, and others) all implement mem

## 星数曲线

```mermaid
xychart-beta
    title "The-AI-Disclosures-Project/Open-Memory-Protocol 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 37 --> 76
    line [40, 48, 49, 52, 53, 54, 55, 56, 57, 58, 61, 63, 64, 68, 69, 73, 73]
```

2026-11-18 40 → 2026-12-17 73（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `23258ca0ed14` · [字段定义](../../DATASET.md)*
