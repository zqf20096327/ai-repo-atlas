# MaximaLabs/dev-mcp-suite

⭐ 97 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MaximaLabs/dev-mcp-suite) · [官网](https://maximalabs.tech) · 个人维护

**为编码 agent 提供持久项目记忆与会话交接的本地 MCP 服务器套件**

四个本地运行的 MCP 服务器：project-memory 提供带 wiki 链接与 384 维本地向量搜索的 Markdown 知识库，devjournal 记录会话时间线、保存交接并恢复上下文，checkpoint 提供独立于 git 的文件快照与回滚，context-pack 提供仓库增量索引、任务简报、依赖影响分析与安全审计。面向独立开发者与 vibe coder，通过 npx 一条命令为已装 MCP 客户端自动写配置，数据全部存本地，零遥测，可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- journal_handoff/journal_resume 实现会话交接与上下文恢复
- 内置零依赖 384 维词频哈希向量引擎的本地离线检索
- checkpoint 提供不触碰 git 树的快照、diff 与回滚
- pack_audit 检测缺失 .gitignore 与泄露的 API key

## 适用场景

- 会话被压缩或重启后让编码 agent 一键恢复项目上下文
- 重构前创建快照以便随时回滚而不污染 git 历史
- 断网或无 API key 环境下离线检索项目记忆
- 提交前审计是否存在密钥泄露

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Dev MCP Suite** is four local, zero-telemetry MCP (Model Context Protocol) servers built for solo developers and 
> L55: |🧠 **`project-memory`**|**Obsidian-Grade Knowledge Vault**: Persistent Markdown notes, wiki-links (`[[note]]`), MOC
> L69: ### Works with any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "MaximaLabs/dev-mcp-suite 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-25", "2026-12-26"]
    y-axis "stars" 95 --> 98
    line [96, 97, 97]
```

2026-11-25 96 → 2026-12-26 97（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6058a9b8979c` · [字段定义](../../DATASET.md)*
