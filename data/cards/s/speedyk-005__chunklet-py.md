# speedyk-005/chunklet-py

⭐ 88 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/speedyk-005/chunklet-py) · [官网](https://speedyk-005.github.io/chunklet-py/latest) · 个人维护

**面向 LLM/RAG 开发者的多格式文本、代码、文档分块 Python 库**

Chunklet-py 是一个 Python 文本分块库，将文本、文档和代码切分为带元数据的块，输出包含来源、span 与结构信息。提供五个工具：SentenceSplitter 句子切分、DocumentChunker 文档分块、CodeChunker 代码分块、SelfTuningChunker 混合语料自适应分块和网页可视化工具。约束式配置允许组合句子、token、行数等限制；支持 60+ 种语言自动检测，可插拔 token 计数器与文档处理器；提供 CLI、库调用和 Web 界面三种使用方式。支持 PDF、DOCX、EPUB 等 15 种文档格式。v3 存在破坏性变更，旧包 chunklet 不再维护。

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

- 五个分块工具覆盖句子、文档、代码与混合语料场景
- 约束式配置：可组合句子/token/section/行数/函数数等限制
- 多格式支持：PDF、DOCX、EPUB、Markdown、HTML、LaTeX 等 15 种
- CLI、Python 库、Web 可视化三重接口，块附带来源/span/AST 元数据

## 适用场景

- 为 RAG 管道预处理文档并生成带元数据的分块
- 对源代码做保留结构的分块以供 LLM 处理
- 多语言文本的句子切分与语言检测
- 用可视化工具调参观察分块效果

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L44: **Chunklet-py** is a developer-friendly text splitting library for devs, researchers, and AI engineers. It goes way
> L61: Perfect for prepping data for LLMs, building RAG systems, or powering AI search - Chunklet-py gives you the precisi

## 星数曲线

```mermaid
xychart-beta
    title "speedyk-005/chunklet-py 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-11-13 88 → 2026-12-12 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3d65f0e51179` · [字段定义](../../DATASET.md)*
