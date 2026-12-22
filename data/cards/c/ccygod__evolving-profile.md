# ccygod/evolving-profile

⭐ 25 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ccygod/evolving-profile) · [官网](https://ccygod.github.io/evolving-profile/) · 个人维护 · 中文 README

**本地优先的 AI Agent 记忆层：跨 6+ 宿主共享记忆与偏好**

以 MCP 服务与本地命令行形式提供的 Agent 记忆系统，100% 本地运行、不上传云端，MIT 许可。提供 7 个组合能力：主路由分层扫描、5 维条件偏好提取、三层场景摘要、实体图谱与双时态事实、分层召回（164ms Recall）与穷举 Research、独立 Agent 过程记忆、全路径可视化追踪。可同时接入 Codex、Claude Code、Claude Desktop、豆包等宿主。附带自建评测流程与统计准入规则；README 明确标注所有数字来自作者单用户自建题库，无第三方复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个组合：主路由、5D 偏好、三层摘要、实体图谱、分层检索、过程记忆、追踪图谱
- 跨 6+ 宿主共享同一本地记忆库（MCP 客户端均可接入）
- 自建评测与统计准入规则，一次完整评测零模型 token
- PersonaMem-32K 94.6%、LongMemEval-S 91.7% 的基准结果（含证据边界声明）

## 适用场景

- 给 Claude Code / Codex 等 Agent 挂载跨会话的本地长期记忆
- 需要可溯源、可退役治理的生产级记忆库
- 在多个 AI 宿主之间同步同一份用户偏好与项目状态

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L38: **Evolving Profile (EP 7.0)** breaks all four walls with **7 engineered combos** running 100% locally on your machi
> L97: One local Bank can be fed and queried simultaneously by **Codex**, **Claude Code CLI**, **Claude Desktop (Cowork/lo

## 星数曲线

```mermaid
xychart-beta
    title "ccygod/evolving-profile 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-16", "2026-12-22"]
    y-axis "stars" 22 --> 58
    line [49, 54, 55, 25, 25]
```

2026-11-30 49 → 2026-12-22 25（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `012bf7a16ec0` · [字段定义](../../DATASET.md)*
