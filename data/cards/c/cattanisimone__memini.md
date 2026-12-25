# cattanisimone/memini

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/cattanisimone/memini) · [官网](https://memini.simone3-cattani.chatgpt.site/) · 个人维护

**自托管的 AI 助手共享记忆库：Markdown 知识库+MCP 接入**

为多个 AI 助手提供共享私有 Markdown 知识库的自托管系统：extractor 将文件、WhatsApp 片段、ChatGPT 导出、.eml 邮件等来源发布为带证据的 Raw 条目，Dreamer 将其综合为带引用的 Wiki 页面并写入私有 Git 存储，检索层结合词匹配与可选的 E5/pgvector 向量。助手通过本地 stdio MCP 或 HTTPS+OAuth 网关访问，支持 forget ledger 阻止已删除证据返回。本地模式单机运行，混合模式依赖 GitHub 存储与 Supabase。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 网关提供 search/fetch/context/changes 四类读取工具与分离权限
- 每个回答可追溯至 Git 修订版本与原始证据
- 内置 text/WhatsApp/ChatGPT 导出/.eml 文件读取器（默认关闭）
- forget ledger 生效时网关拒绝返回历史修订

## 适用场景

- 在一个助手中保存笔记，在另一个助手中查询并引用
- 把 ChatGPT 对话导出与邮件导入为可检索的个人知识库
- 需要每条 AI 回答都能回溯到原始来源的场景

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Memini gives your AI assistants a shared, private Markdown wiki. Save a note in one assistant and ask about it in an
> L164: |MCP gateway|How clients search, fetch and capture with separate permissions|
> L130: Each installation decides which document sources and operations it permits. Check how the scheduled Dreamer access

## 星数曲线

```mermaid
xychart-beta
    title "cattanisimone/memini 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-21 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8e030036e560` · [字段定义](../../DATASET.md)*
