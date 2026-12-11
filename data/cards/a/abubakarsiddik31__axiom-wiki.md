# abubakarsiddik31/axiom-wiki

⭐ 113 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/abubakarsiddik31/axiom-wiki) · [官网](https://abubakarsiddik31.github.io/axiom-wiki/) · 个人维护

**让 LLM 把文档编译成可被 Agent 查询的 Markdown 知识库**

读取 PDF、Markdown、网页、YouTube 字幕与代码库，在摄取阶段用 LLM 将内容合成为带 YAML frontmatter 的互链 Markdown wiki 页面；源文件变更时基于 SHA-256 哈希增量重建受影响页面。内置 BM25 加向量嵌入（Gemini/OpenAI/Ollama）混合搜索与嵌入式 Orama 索引，声明附带可校验的引用定位符并提供 lint 校验。提供本地 Web 应用、终端浏览及 MCP server，供 Claude Code、Cursor、Windsurf 等读取与更新 wiki。需 Node.js 22.13+，pre-1.0 阶段命令与磁盘布局可能变更，不面向数百万文档规模的语料。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 摄取期编译替代查询期检索，读 wiki 不消耗 token
- 引用定位符可用 lint --forensic 对照原文校验并接入 CI
- MCP server 暴露 read_page、search_wiki、verify_citations 等工具
- 支持 9 家 LLM 提供商，可用 Ollama 全本地离线运行

## 适用场景

- 把个人论文与文档整理成可持续维护的互链知识库
- 让 Claude Code 等 Agent 通过 MCP 检索与更新项目 wiki
- 本地离线环境下用 Ollama 编译私有文档
- 在 CI 中校验 wiki 引用是否指向真实出处

## 场景标签

`知识库管理` `文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7:  A knowledge base an LLM keeps up to date: compiles documents into a linked Markdown wiki that agents can query over
> L33: - **Agent-ready:** an MCP server lets Claude Code, Cursor and Windsurf read, search and update the wiki.

## 星数曲线

```mermaid
xychart-beta
    title "abubakarsiddik31/axiom-wiki 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-11"]
    y-axis "stars" 111 --> 114
    line [112, 113, 113]
```

2026-11-28 112 → 2026-12-11 113（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0a6c3f29d5e1` · [字段定义](../../DATASET.md)*
