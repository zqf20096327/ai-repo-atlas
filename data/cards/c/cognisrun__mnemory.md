# cognisrun/mnemory

⭐ 292 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/cognisrun/mnemory) · 组织维护

**自托管的 AI agent 长期记忆 MCP 服务器**

自托管的 MCP 服务器，为 AI 助手提供跨会话持久记忆：单次 LLM 调用完成事实抽取、元数据分类、去重与矛盾消解；向量存储保存可检索摘要，S3/MinIO 保存详细内容（artifact）。支持配置 TTL 的记忆生命周期、三阶段健康检查（fsck）、多查询语义搜索与管理 UI。需 OpenAI 兼容 API key，默认 uvx 一键启动；生产部署配合 Qdrant 与 Kubernetes。提供 REST API + MCP 双接口、16 个 MCP 工具与 Prometheus 监控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次 LLM 调用完成事实抽取、分类、去重与矛盾消解
- 两层存储：向量库摘要 + artifact 详细内容
- 三阶段健康检查检测重复、矛盾与提示注入
- REST API + MCP 双接口，16 个 MCP 工具

## 适用场景

- 让 Claude Code / ChatGPT / Cursor 等客户端跨会话记住用户偏好与决策
- 自托管环境下管理 AI 助手的个人化记忆数据
- 生产环境部署带认证与用户隔离的 agent 记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Give your AI agents persistent memory. mnemory is a self-hosted MCP server that adds personalization and long-term 
> L35: - **REST API + MCP** — Dual interface with the same backend. 16 MCP tools + full REST API with OpenAPI spec. Build 

## 星数曲线

```mermaid
xychart-beta
    title "cognisrun/mnemory 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 287 --> 293
    line [288, 290, 292, 292]
```

2026-12-10 288 → 2026-12-24 292（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0df1b42ec70f` · [字段定义](../../DATASET.md)*
