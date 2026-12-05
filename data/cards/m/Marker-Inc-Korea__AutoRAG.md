# Marker-Inc-Korea/AutoRAG

⭐ 6,488 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · 组织维护

**本地优先的个人文档检索 Agent：索引电脑文件并生成带引用的回答**

AutoRAG 2.0 定位为个人图书管理员 Agent：对本地文件、即时通讯记录、邮件、GitHub、Obsidian 等数据源建立索引，通过混合关键词+语义搜索（含 reranker）回答问题并附出处引用。支持桌面应用（Dazzi）、TUI、CLI、Messenger、MCP server、TypeScript API 多种使用界面；语义索引由本地 Qwen3-Embedding-0.6B 引擎运行，密钥加密存储。原 RAG AutoML 工具移入 legacy/ 目录，以维护模式继续发布 PyPI 包。最低系统内存 8 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合关键词+语义搜索，回答附出处引用
- 本地嵌入引擎 Qwen3-Embedding-0.6B，文件内容默认不发送远端
- 多界面形态：桌面应用 Dazzi、TUI、CLI、Telegram/Discord、MCP server、TypeScript API
- 文件去重与版本堆叠（Latest/Similar/Exact 标签）

## 适用场景

- 像问同事一样向 Agent 提问，让它读本地文件并给出带引用的回答
- 把本地文件检索能力通过 MCP server 提供给编码 Agent
- 管理同一文档的多个版本副本并查看差异
- 跨 Slack、Telegram、邮箱等多个渠道统一搜索

## 场景标签

`RAG` `语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: it finds, reads, and cites anything on your computer.**
> L88: - **Embedded on your machine.** Semantic indexing runs on MinSync's local
> L131: The app is one way in. The same librarian runs on **macOS, Linux, and Windows** across every surface. **Minimum sy

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 5047 --> 6619
    line [5251, 5178, 5408, 5634, 5671, 5703, 5732, 5818, 5846, 5897, 6003, 6014, 6082, 6094, 6142, 6157, 6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488]
```

2026-11-02 5,251 → 2026-12-05 6,488（+1,237）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `880a784a2dd1` · [字段定义](../../DATASET.md)*
