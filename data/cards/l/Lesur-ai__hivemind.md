# Lesur-ai/hivemind

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Lesur-ai/hivemind) · [官网](https://lesur.ai/hivemind) · 组织维护

**自托管的 AI agent 共享记忆服务：跨工具持久记忆与上下文**

以 MCP 服务形式运行的开源记忆与上下文层，供不同厂商的 AI 助手与 agent 读写同一份持久记忆。记忆按空间（spaces）组织，分 short（笔记）、mid（摘要，需 chat 模型）、long（知识图谱，需 chat 与 embedding 模型）三级；支持文档摄取并按语义检索，个人空间私有、可发布到团队共享空间并按人/组/agent 分配读写权限。提供 Portal 界面查看笔记、摘要、文档与审计日志，本地模式用 SQLite，团队部署用 S3 与 OAuth/OpenID Connect。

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

- 通过 MCP 协议让 Claude、ChatGPT、Mistral、Qwen 等驱动的 agent 共享同一记忆
- 三级记忆结构：short 笔记（无需模型）、mid 摘要、long 语义知识图谱
- 个人空间私有、选择性发布到团队空间，按空间分配读写权限并记录审计日志
- 可选用 Ollama 或任何 OpenAI 兼容服务器上的自托管模型

## 适用场景

- 在多个 agent 工具之间交接任务，新会话读取上一工具留下的笔记与摘要
- 记录一次项目决策，团队所有 agent 后续会话都能读到
- 让 agent 按语义搜索已摄取的规格、合同或研究笔记
- 团队内部署共享记忆服务并管理各 agent 的访问权限

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L38: Hivemind is a memory and context layer for AI agents. It does two things:
> L42:  Model Context Protocol (MCP). They write
> L104: to open-source models you run on your own hardware with Ollama or any

## 星数曲线

```mermaid
xychart-beta
    title "Lesur-ai/hivemind 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 26 --> 41
    line [27, 30, 32, 33, 34, 38, 39, 40, 40]
```

2026-12-04 27 → 2027-01-02 40（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ab8895b2809d` · [字段定义](../../DATASET.md)*
