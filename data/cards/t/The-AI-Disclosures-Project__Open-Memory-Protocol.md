# The-AI-Disclosures-Project/Open-Memory-Protocol

⭐ 78 · CSS · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [官网](https://openmemoryprotocol.org) · 组织维护

**为 AI agent 记忆提供可移植互操作的开源协议规范**

由 AI Disclosures Project 托管、与 IBM 和 Mozilla 共同召集的开源协议倡议，制定 AI-agent 记忆的开放规范 OMP。核心是两份规范文件：SPEC.md 定义记忆对象、来源元数据、版本化、遗忘及导出/导入机制；RUNTIME.md 定义 remember/recall/forget 等共享运行时调用。当前为编辑草案 v0.6.1，v1.0 计划于 2026 年底/2027 年初发布，尚无参考实现，代码放在独立仓库；首个目标载体是 Claude Code、Codex、goose 等 coding-agent harness。规范文档采用 CC BY 4.0 许可，治理由技术指导组负责，2027 年底移交 Agentic AI Foundation。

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

- 记忆跨系统导出/导入，保留作者、来源与遗忘历史
- 共享运行时调用 remember/recall/forget，多 agent 共用一份记忆
- 规范分 SPEC.md（记忆对象与迁移）与 RUNTIME.md（共享运行时）两份核心文件
- 2027 年底计划移交 Linux Foundation 旗下 Agentic AI Foundation

## 适用场景

- 在有状态 agent 从一个 harness 迁移到另一个时搬运其记忆
- 企业更换记忆提供方时避免重新摄取派生记忆对象
- 为多个 agent 和工具构建共用的记忆层

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: The Open Memory Protocol Initiative (OMPI) is building the Open Memory Protocol (OMP), an open protocol for AI-agen
> L114: The coding-agent harnesses surveyed (Claude Code, Codex, goose, OpenClaw, Letta Code, and others) all implement me

## 星数曲线

```mermaid
xychart-beta
    title "The-AI-Disclosures-Project/Open-Memory-Protocol 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27"]
    y-axis "stars" 51 --> 80
    line [53, 54, 55, 56, 57, 58, 61, 63, 64, 68, 69, 73, 74, 75, 77, 78, 78]
```

2026-11-28 53 → 2026-12-27 78（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fb7b0d18f73f` · [字段定义](../../DATASET.md)*
