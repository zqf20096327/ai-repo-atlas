# dide0x0/pamyat

⭐ 4 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dide0x0/pamyat) · 个人维护

**本地离线的聊天记录自然语言搜索与摘要 CLI 工具**

命令行工具，将 WhatsApp、Telegram、Discord、Signal、Slack 的导出文件导入单个 SQLite 文件，构建关键词（FTS5/BM25）与语义向量的混合索引，用 RRF 融合排序，支持自然语言问答式检索、上下文查看、联系人统计、主题时间线、承诺提取与 Markdown/JSON/CSV/HTML 导出。阿拉伯语场景做了变体归一化、方言词扩展与轻词干化。摘要与任务提取通过本地 Ollama 完成，数据不出设备；无模型时可用哈希回退索引。通过 MCP 服务器向 Claude Desktop、Cursor 等本地客户端暴露索引。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FTS5(BM25)+向量检索+RRF 融合的混合搜索，支持行内过滤语法
- 阿拉伯语归一化、方言扩展与轻词干化检索
- 本地 Ollama 摘要与承诺提取（granite3.2:8b，仅 loopback）
- 内置 MCP 服务器（pamyat mcp）暴露 8 个工具给本地 agent

## 适用场景

- 在本地检索多年 WhatsApp/Telegram 聊天记录而不上传云端
- 用自然语言提问找到聊天中达成的约定或承诺
- 为阿拉伯语聊天档案做归一化检索与 RTL 导出
- 通过 MCP 让本地 agent 查询自己的聊天索引

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: **Память** (Russian for "memory") is a fully local command-line tool. It imports chat exports from WhatsApp, Telegr
> L46: |Arabic summaries|Through local Ollama (`granite3.2:8b`) with fixed, skimmable Arabic sections|
> L50: |Fallback index|Works fully without model downloads: word and n-gram matching with one command|

## 星数曲线

```mermaid
xychart-beta
    title "dide0x0/pamyat 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-30 4 → 2027-01-02 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `46cd5914c5f5` · [字段定义](../../DATASET.md)*
