# The-AI-Disclosures-Project/Open-Memory-Protocol

⭐ 78 · CSS · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [官网](https://openmemoryprotocol.org) · 组织维护

**面向 AI agent 记忆的可移植互操作开放协议规范**

由 AI Disclosures Project 托管、IBM 与 Mozilla 共同召集的开放协议制定计划，目标是让 AI agent 的记忆可导出导入并在多个 agent 间共享。核心规范为两个文件：SPEC.md 定义记忆对象、元数据、来源与导出导入；RUNTIME.md 定义 remember/recall/forget 等运行时调用。当前为编辑草案 v0.6.1，v1.0 计划于 2026 年底/2027 年初发布，尚无参考实现，首个适配目标是 Claude Code、Codex、goose、Letta Code 等编码 agent harness。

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

- SPEC.md 定义记忆对象、来源、版本、遗忘与导出导入格式
- RUNTIME.md 定义 remember/recall/forget 等共享记忆调用与一致性档位
- 由 AI Disclosures Project 托管，IBM 与 Mozilla 共同召集，多家公司列为实施伙伴
- 计划 2027 年底移交 Linux 基金会下的 Agentic AI Foundation

## 适用场景

- 把有状态 agent 从一个 harness 迁移到另一个而不丢失记忆历史
- 企业更换记忆供应商时保留来源与权限信息
- 多个 agent 工具读写同一份共享记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: The Open Memory Protocol Initiative (OMPI) is building the Open Memory Protocol (OMP), an open protocol for AI-agen
> L114: The coding-agent harnesses surveyed (Claude Code, Codex, goose, OpenClaw, Letta Code, and others) all implement me

## 星数曲线

```mermaid
xychart-beta
    title "The-AI-Disclosures-Project/Open-Memory-Protocol 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 46 --> 79
    line [48, 49, 52, 53, 54, 55, 56, 57, 58, 61, 63, 64, 68, 69, 73, 74, 75, 77]
```

2026-11-25 48 → 2026-12-24 77（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cec00e35acd9` · [字段定义](../../DATASET.md)*
