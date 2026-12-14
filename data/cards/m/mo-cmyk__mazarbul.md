# mo-cmyk/mazarbul

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/mo-cmyk/mazarbul) · 个人维护

**给 AI agent 提供本地化、可审计的记忆与结构化数据层**

单个 Go 二进制 `maz`，通过 MCP 供 Claude Code、Cursor 等任意 MCP agent 读写：自由文本记忆与类型化实体/关系/事实存于同一本地库。底层为 append-only 的 ed25519 签名事件日志，投影为图索引、向量索引与全文检索，经 git 同步并以 CRDT 合并；每条事实带来源，`maz blame` 可审计变更。默认不配置服务端聊天模型，仅需本地 embedding 模型做语义召回；Anthropic API 或本地 Ollama 模型为可选。安装提供脚本、Homebrew、MCP Bundle 与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件溯源+签名日志为唯一事实源，索引可由 `maz rebuild` 重建
- 四路混合召回：向量、BM25、图遍历、名称嵌入融合排序
- git/CRDT 多设备无冲突同步，纯文本 JSONL 存储
- MCP 服务器 + CLI 双形态，发布至官方 MCP Registry

## 适用场景

- 让跨会话的编码 agent 记住项目上下文与决策
- 把 Obsidian/Markdown 笔记库导入为可查询知识图谱
- 维护个人 CRM 或团队共享加密记忆库
- 通过 captureExternal 给 Notion/Linear 等外部工具建索引指针

## 场景标签

`编码 Agent` `知识库管理` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L19: Mazarbul is the place your agents remember. A single local binary, `maz`, that any MCP-aware agent (Claude Code, Cu
> L23: And it runs headless. One lean binary gives you a CLI and an MCP server, with no separate database server to stand 
> L36: The agent that calls Mazarbul over MCP (Claude Code, Cursor, your own) is already a strong model, so let it do the 

## 星数曲线

```mermaid
xychart-beta
    title "mo-cmyk/mazarbul 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `fa12dc622539` · [字段定义](../../DATASET.md)*
