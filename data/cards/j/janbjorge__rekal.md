# janbjorge/rekal

⭐ 53 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/janbjorge/rekal) · [官网](https://janbjorge.github.io/rekal/) · 个人维护

**为 AI 编码 agent 提供本地 SQLite 长期记忆的 CLI 工具**

rekal 是一个命令行工具，agent 通过 shell 调用三条命令（recall/store/delete）来存取持久事实，如用户偏好与项目决策。每条记忆存于单个 SQLite 文件，双索引：FTS5 做 BM25 关键词检索，sqlite-vec 存 384 维向量，召回得分按 0.4 关键词 + 0.4 语义 + 0.2 新近度合成。嵌入由 fastembed 在本地计算（BAAI/bge-small-en-v1.5，ONNX），无需云服务或 API key，唯一网络调用是首次下载嵌入模型（约 67 MB）。需 Python 3.11+。README 明确说明它是纯 CLI 而非 MCP server，不向 agent 上下文添加工具 schema。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 关键词、向量相似度与新近度混合评分的召回机制
- 嵌入本地计算，无需云服务或 API key
- 单 SQLite 文件存储，无数据库服务器或独立向量库
- Claude Code 插件可在每轮提示注入记忆并在压缩前保存事实

## 适用场景

- 让编码 agent 跨会话记住我的项目偏好和技术决策
- 在 Claude Code 中自动注入与当前任务匹配的历史记忆
- 本地离线保存 agent 工作记忆并直接复制文件备份

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: rekal is a command-line tool your agent runs from the shell. As your agent works, it stores durable facts in rekal,
> L25: - It is a plain CLI, not an MCP server, so it adds no tool schemas to the agent's context. The agent learns three c
> L52: Everything lives in one SQLite file. Each memory is a row with its content, project, tags, and timestamps. rekal in

## 星数曲线

```mermaid
xychart-beta
    title "janbjorge/rekal 星数(近 5 点)"
    x-axis ["2026-11-17", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 51 --> 54
    line [52, 53, 52, 53, 53]
```

2026-11-17 52 → 2026-12-16 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b1062aff47b7` · [字段定义](../../DATASET.md)*
