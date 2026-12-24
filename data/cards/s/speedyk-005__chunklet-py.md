# speedyk-005/chunklet-py

⭐ 88 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/speedyk-005/chunklet-py) · [官网](https://speedyk-005.github.io/chunklet-py/latest) · 个人维护

**面向 LLM/RAG 的多语言文本、代码、文档分块 Python 库**

提供五个可组合工具：SentenceSplitter（句子切分，底层委托 yasbd-lib）、DocumentChunker（语义边界文档分块）、CodeChunker（保留代码结构的分块）、SelfTuningChunker（混合文本/代码自适应）与 ChunkVisualizer（网页可视化调参）。支持 60+ 语言自动检测、约束式限制（句子/Token/行/函数）、块间重叠与含来源、跨度、AST 的元数据，读取 PDF/DOCX/EPUB/HTML 等 15 种格式。面向开发者、研究者与 AI 工程师，通过 pip、源码或 CLI 安装使用；v3 存在破坏性变更需查阅迁移指南。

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

- 约束式分块：可组合句子、Token、行、函数等限制
- 60+ 语言自动检测并应用对应切分规则
- 读取 PDF/DOCX/EPUB/HTML 等 15 种文档格式
- CLI、Python 库、Web 可视化三种使用接口

## 适用场景

- 为 RAG 系统准备文本/文档/代码分块数据
- 多语言语料的句子边界检测与切分
- 通过可视化界面调参观察分块效果

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L44: **Chunklet-py** is a developer-friendly text splitting library for devs, researchers, and AI engineers. It goes way
> L61: Perfect for prepping data for LLMs, building RAG systems, or powering AI search - Chunklet-py gives you the precisi

## 星数曲线

```mermaid
xychart-beta
    title "speedyk-005/chunklet-py 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-11-25 88 → 2026-12-24 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `61508cad74b6` · [字段定义](../../DATASET.md)*
