# speedyk-005/chunklet-py

⭐ 88 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/speedyk-005/chunklet-py) · [官网](https://speedyk-005.github.io/chunklet-py/latest) · 个人维护

**为 LLM/RAG 流水线提供句子、文档、代码分块的 Python 库**

面向开发者、研究人员与 AI 工程师的文本分块库，将文本、文档与源代码切成带元数据的块，供 RAG 流水线与 LLM 应用做数据准备。提供五个工具：SentenceSplitter（39 种语言句子切分）、DocumentChunker、CodeChunker、SelfTuningChunker 与网页可视化器，支持 60+ 种语言自动检测，通过句子/token/章节/行数/函数数等可组合约束控制块大小。以 pip 安装，含 CLI 与库接口，文档格式处理、代码分块、语言检测为可选依赖。v3 存在破坏性变更，旧包 chunklet 不再维护。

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

- SentenceSplitter/DocumentChunker/CodeChunker/SelfTuningChunker 四类分块器与网页可视化器
- 60+ 种语言自动检测与语言特定切分算法（句子切分委托 yasbd-lib）
- 支持 PDF/DOCX/EPUB/HTML/Markdown 等 15 种文档格式
- CLI、Python 库、Web 三种使用接口

## 适用场景

- 为 RAG 流水线准备文本/文档分块
- 对源代码按语法结构分块后入库检索
- 把混合文本与代码的语料库自动调参切块

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L44: **Chunklet-py** is a developer-friendly text splitting library for devs, researchers, and AI engineers. It goes way
> L61: Perfect for prepping data for LLMs, building RAG systems, or powering AI search - Chunklet-py gives you the precisi
> L301: Chunklet-py is a specialized, drop-in replacement for the chunking step in any RAG pipeline. It handles text, docu

## 星数曲线

```mermaid
xychart-beta
    title "speedyk-005/chunklet-py 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-12-02 88 → 2027-01-01 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `344010939ff7` · [字段定义](../../DATASET.md)*
