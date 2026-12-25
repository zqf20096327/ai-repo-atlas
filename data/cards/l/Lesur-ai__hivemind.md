# Lesur-ai/hivemind

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Lesur-ai/hivemind) · [官网](https://lesur.ai/hivemind) · 组织维护

**自托管的 AI agent 共享记忆层：跨厂商 MCP 记忆服务**

以 MCP 服务形式提供的记忆与上下文层：agent 通过 Model Context Protocol 连接同一记忆库，写入观察与决策、读取他人留下的内容；个人空间私有、可发布到团队空间形成集体记忆。记忆分 short（笔记，无需模型）、mid（Markdown 摘要）、long（知识图谱+语义检索）三级，chat/embedding 模型由用户自选（云端或本地）。支持文档摄取、Portal 管理界面、OAuth 连接器、SQLite 本地模式与团队服务器部署。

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

- 三级记忆：short 笔记 / mid 摘要 / long 知识图谱与语义检索
- 通过 MCP 协议接入任意厂商的 agent，个人空间与团队空间权限分离
- 文档摄取后台任务，agent 按语义检索规格/合同/政策等资料
- Portal 提供 spaces、consolidation、audit、analytics 界面与 S3 备份

## 适用场景

- 让团队多个 agent 共享项目决策与上下文，避免重复解释
- 任务从 Claude Code 交接给 Codex 时读取先前留下的笔记
- 让每个 agent 语义搜索团队摄取的规格、合同和研究笔记

## 场景标签

`Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L38: Hivemind is a memory and context layer for AI agents. It does two things:
> L42:  Model Context Protocol (MCP). They write
> L7: Open-source, self-hosted memory and context for AI agents from any vendor.

## 星数曲线

```mermaid
xychart-beta
    title "Lesur-ai/hivemind 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 24 --> 40
    line [25, 27, 30, 32, 33, 34, 38, 39, 39]
```

2026-11-26 25 → 2026-12-25 39（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fd4dd6802455` · [字段定义](../../DATASET.md)*
