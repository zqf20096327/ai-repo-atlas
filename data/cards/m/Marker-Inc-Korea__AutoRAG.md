# Marker-Inc-Korea/AutoRAG

⭐ 6,664 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · 组织维护 · 中文 README

**个人本地文档管理员 agent：检索、阅读并带引用回答电脑文件问题**

AutoRAG 2.0 将原 RAG AutoML 工具重构为面向办公场景的个人图书管理员 agent：以混合关键词+语义检索（含 reranker）在本地文件及 Slack、Telegram、Notion、GitHub 等数据源中查找内容，回答时附带出处引用与证据面板；提供 Dazzi 桌面应用、TUI、CLI、Messenger、MCP server 与 TypeScript API 多种使用面。语义索引用本地 Qwen3-Embedding-0.6B 运行，密钥存于系统加密存储；旧版 AutoRAG 移入 legacy/ 目录以维护模式继续提供 PyPI 发布。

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

- 混合关键词+语义检索并输出带出处引用的回答与证据面板
- 本地嵌入引擎 MinSync Qwen3-Embedding-0.6B，文件内容默认不上传远程
- 同一引擎覆盖桌面应用、TUI、CLI、Messenger、MCP server、TS API 六种入口
- 重复文件检测与版本堆叠（Latest/Similar/Identical 标签）

## 适用场景

- 在本地文件和聊天记录中提问并得到带引用的回答
- 让 agent 自动整理和分拣新进入某文件夹的文件
- 通过 MCP server 给 Claude Code 等编码 agent 提供文件检索能力
- 跨 Slack、Telegram、Notion 等数据源做统一搜索

## 场景标签

`RAG` `文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: it finds, reads, and cites anything on your computer.**
> L88: - **Embedded on your machine.** Semantic indexing runs on MinSync's local
> L139: |**MCP server**|Feeding retrieval to Claude Code, Codex, and other agents|AutoRAG Lite MCP Server|

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5283 --> 6789
    line [5408, 5634, 5671, 5703, 5732, 5818, 5846, 5897, 6003, 6014, 6082, 6094, 6142, 6157, 6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6664]
```

2026-11-08 5,408 → 2026-12-08 6,664（+1,256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `74b6a500dc2b` · [字段定义](../../DATASET.md)*
