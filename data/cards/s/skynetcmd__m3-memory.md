# skynetcmd/m3-memory

⭐ 33 · Python · Apache-2.0 · 推送 2026-11-07 · [GitHub](https://github.com/skynetcmd/m3-memory) · [官网](https://github.com/skynetcmd/m3-memory) · 个人维护

**给 AI 助手提供本地持久记忆层的 MCP 记忆后端**

m3 是面向 AI 代理的本地优先记忆层，以 MCP 服务器和 CLI 两种接口对外提供。它把事实、决策、偏好与对话历史存为带类型、置信度、来源与版本历史的记忆，支持混合检索（BM25 + 本地 BGE-M3 嵌入 + MMR）、写入时自动矛盾检测、显式 supersede、最多 3 跳的实体知识图谱，以及后台认知循环整理记忆。默认 SQLite 单文件存储、可离线运行，PostgreSQL 可作多机共享后端；含 GDPR 导出/删除与读取审计日志。面向同时使用 Claude Code、Codex、Cursor、Gemini CLI 等多个助手的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器 + JSON 命令行双接口，多助手共享同一记忆库
- 混合检索：BM25 关键词 + 本地 BGE-M3 语义 + MMR 多样性重排
- 版本历史与矛盾检测：写入时自动 supersede，支持 as_of 查询
- LongMemEval-S 基准 91.8% 首位命中（k=8 时 99.2%，见描述）

## 适用场景

- 让多个 AI 助手跨会话、跨工具记住项目决策与偏好
- 新会话中直接续接上次工作进度，无需重复交代背景
- 需要本地离线、GDPR 合规记忆存储的代理部署

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L42: m3 is a **memory layer** for AI agents: the AI assistants that work for you, such as
> L46: through MCP, the standard way AI assistants connect to tools, and you can use it from
> L199: m3 is a persistent, local-first memory layer for AI agents: an MCP server and a

## 星数曲线

```mermaid
xychart-beta
    title "skynetcmd/m3-memory 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-30", "2026-12-07", "2026-12-08"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-08 30 → 2026-12-08 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `615a99dfe218` · [字段定义](../../DATASET.md)*
