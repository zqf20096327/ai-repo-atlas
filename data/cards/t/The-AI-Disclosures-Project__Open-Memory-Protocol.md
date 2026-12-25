# The-AI-Disclosures-Project/Open-Memory-Protocol

⭐ 78 · CSS · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/The-AI-Disclosures-Project/Open-Memory-Protocol) · [官网](https://openmemoryprotocol.org) · 组织维护

**AI-agent 记忆的开放互操作协议规范（预 1.0）**

由 AI Disclosures Project 托管、IBM 与 Mozilla 共同召集的开放协议项目，为 AI-agent 记忆定义两个能力：通过标准化导出/导入在系统间迁移记忆并保留作者、来源与遗忘历史；通过统一的 remember/recall/forget 等调用让多个 agent 共享同一记忆。仓库仅承载协议规范文档（SPEC.md、RUNTIME.md），v1.0 尚在制定中，暂无参考实现；首个目标是编码 agent harness。治理采用 TSG 与 DCO，规范文档以 CC BY 4.0 发布。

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

- 记忆对象标准化：正文加元数据、来源溯源、链接与版本、遗忘与导出/导入
- 统一运行时调用：remember、recall、lookup、forget、observe、decorate
- 共享记忆作为可选 profile，配套一致性等级（conformance profiles）
- IBM、Mozilla 共同召集，多家记忆与基础设施厂商参与

## 适用场景

- 把有状态 agent 从一个 harness 迁移到另一个而保留记忆历史
- 企业更换记忆供应商时无需重新摄入派生记忆对象
- 多个 agent 与工具基于同一份共享记忆协作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: The Open Memory Protocol Initiative (OMPI) is building the Open Memory Protocol (OMP), an open protocol for AI-agen
> L19: - **Sharing memory through a common runtime.** Agents write, read and forget memories through the same calls (`reme
> L68: - OMP is pre-1.0 and has no reference implementation yet. The first target is coding-agent harnesses such as Claude

## 星数曲线

```mermaid
xychart-beta
    title "The-AI-Disclosures-Project/Open-Memory-Protocol 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 47 --> 80
    line [49, 52, 53, 54, 55, 56, 57, 58, 61, 63, 64, 68, 69, 73, 74, 75, 77, 78]
```

2026-11-26 49 → 2026-12-25 78（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `08e9dbcfff1b` · [字段定义](../../DATASET.md)*
