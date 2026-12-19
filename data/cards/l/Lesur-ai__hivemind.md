# Lesur-ai/hivemind

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Lesur-ai/hivemind) · [官网](https://lesur.ai/hivemind) · 组织维护

**给多厂商 AI agent 提供共享长期记忆与上下文的自托管 MCP 服务**

自托管的 MCP 记忆服务：让 Claude、ChatGPT、Mistral、Qwen 等不同厂商驱动的 agent 通过 Model Context Protocol 连接同一份记忆，写入观察与决策、读取他人留下的笔记。记忆按空间组织，分 short/mid/long 三层，mid/long 需调用用户自选的 chat 与 embedding 模型；支持文档摄取并按语义检索。提供个人私有空间与团队共享空间及权限管理，带 Portal 界面查看笔记、摘要与活动。需 Docker 部署，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议让多厂商 agent 共享同一份记忆，可自托管
- 三层记忆结构（short 笔记 / mid 摘要 / long 知识图谱）
- 文档摄取并按语义检索，作为 agent 的长上下文来源
- 个人/团队空间与读写权限管理，附 Portal 管理界面

## 适用场景

- 团队多个 agent 之间交接任务与共享项目决策记录
- 让 AI 助手记住项目背景，免去每次重复解释
- 把规格书、合同等文档给 agent 做语义检索
- 为个人与团队成员分别保留私有记忆并选择性共享

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L38: Hivemind is a memory and context layer for AI agents. It does two things:
> L42:  Model Context Protocol (MCP). They write
> L104: to open-source models you run on your own hardware with Ollama or any

## 星数曲线

```mermaid
xychart-beta
    title "Lesur-ai/hivemind 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 24 --> 39
    line [25, 27, 30, 32, 33, 34, 38, 38]
```

2026-11-20 25 → 2026-12-19 38（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `464894c39743` · [字段定义](../../DATASET.md)*
