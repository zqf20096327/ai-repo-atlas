# nischalk17/Citewell

⭐ 5 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/nischalk17/Citewell) · 个人维护

**文档问答工具：页级引用、拒答与声明核查**

Citewell 是一个文档问答 Web 应用：上传 PDF/DOCX/TXT 后用 RAG 提问，答案带编号的页级来源引用，低相似度时走拒答门槛不调用模型，可选对答案逐条声明做核查（supported/unsupported/uncited），另支持长文档 map-reduce 摘要、翻译成尼泊尔语、提示注入加固与共享 API key 限流。后端 FastAPI + ChromaDB + Gemini，前端 React 19。README 标注为早期原型，引用保真度与拒答机制尚未在标注数据集上评估，扫描版 PDF 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 页级来源引用，答案中 [n] 标记映射到 sources 数组
- 拒答门槛：最佳块余弦相似度低于阈值时不调用模型
- 可选逐条声明核查（LLM judge）与 map-reduce 长文摘要
- 上传文档视为不可信输入，做提示注入加固并提供攻击语料测试

## 适用场景

- 对自己上传的报告或论文提问并获得页级出处
- 在文档不含答案时让系统明确拒答而非编造
- 翻译答案为尼泊尔语
- 对长文件生成摘要

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Citewell lets you upload a document (PDF, DOCX or TXT), ask questions about it using retrieval-augmented generation 
> L25: - Backend: FastAPI, ChromaDB (persistent, cosine similarity), pydantic-settings, LangChain text splitters, pypdf, p

## 星数曲线

```mermaid
xychart-beta
    title "nischalk17/Citewell 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-12 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `6f725957cac5` · [字段定义](../../DATASET.md)*
