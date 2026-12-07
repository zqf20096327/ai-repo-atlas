# vlwkaos/ir

⭐ 82 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/vlwkaos/ir) · 个人维护 · 中文 README

**本地 Markdown 知识库跨语言混合搜索引擎，支持 CJK**

面向本地 Markdown 知识库的检索工具：BM25、向量检索与 LLM 重排三级流水线，按置信度逐级触发，多数查询不经过 LLM。常驻 daemon 保持模型常驻内存，LLM 输出缓存于每集合一个 SQLite 文件。支持英文提问匹配韩/中/日文档，CJK BM25 通过可选预处理器实现形态学分词。安装经 Homebrew 或 cargo，向量模式首次使用时从 HuggingFace 下载模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级检索流水线：BM25→混合融合→0.6B 重排，逐级触发
- 跨语言查询：英文问题命中韩/中/日文档，混合或向量模式
- CJK 形态学分词预处理器（lindera+jieba，可自定义可执行程序）
- MCP 接口与源代码辅助证据索引（code domain）

## 适用场景

- 本地笔记库（如 Obsidian vault）的全文与语义混合检索
- 中英/韩英混排知识库的跨语言问答检索
- 为 agent 或 RAG 流程提供 MCP 检索工具
- 笔记关联源代码时按代码证据提升相关笔记排名

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: Local search for markdown knowledge bases, in any mix of languages. BM25 + vector + LLM reranking, entirely on your
> L40:  Search pipeline: tier 0 BM25, tier 1 BM25 and vector in parallel with per-query fusion, tier 2 rerank
> L245: MCP: `aux: ["all"]`. Code results have `"kind": "code"`; `-f` filters apply to documents only.

## 星数曲线

```mermaid
xychart-beta
    title "vlwkaos/ir 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 80 --> 83
    line [82, 81, 82]
```

2026-11-07 82 → 2026-12-07 82（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `cbd86b2f7fb2` · [字段定义](../../DATASET.md)*
