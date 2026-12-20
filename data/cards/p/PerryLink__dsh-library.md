# PerryLink/dsh-library

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 个人维护 · 中文 README

**给 DeepSeek Harness agent 提供带引用可核验的本地文档知识库**

面向 DeepSeek Harness 的社区插件，把本地 Markdown/纯文本/PDF/Word 文档经滑窗切片与嵌入后写入宿主存储域（JSON 或 SQLite），提供 library_add/remove/list、混合检索（BM25+语义 RRF 融合、MMR 重排、相关性过滤、中段规避）、library_cite_check 引用双重校验与 library_diagnose 诊断共 6 个 agent 工具。默认嵌入为确定性哈希，零模型下载、零网络请求；可通过 command 子进程、本地 Ollama 或 OpenAI 兼容端点获得更强语义。限制：哈希嵌入仅词法级相似，不做 OCR，旧版 .doc 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索管线：BM25+语义 RRF 融合、MMR 多样性重排、最强切片钉首尾规避中段丢失
- library_cite_check 用模糊词面+语义相似度逐条核验答案中的 [n] 引用
- library_remove 用确定性签名探测残留索引，清除结果可验证
- 默认哈希嵌入零下载零网络，可选 ollama/OpenAI 兼容端点/子进程后端

## 适用场景

- 让本地 agent 查询我的文档并带 [n] 引用回答
- 核验 agent 回答中的引用是否真的来自知识库
- 完全离线环境下构建本地文档检索库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的本地文档知识库：按路径导入、滑窗切片、本地嵌入，混合检索返回带、`[n]` 标记的结果页，引用和删除都有可验证的落点。
> L42: `dsh-library` 把你的 Markdown、纯文本、PDF 与 Word 文档变成 agent 可查询的本地知识库。`library_add` 按路径读入文档（PDF/docx 先抽取文本）、做滑窗切片并写入宿主的 `d
> L87: - **`library_add` / `library_remove` / `library_list`** —— 按路径导入文档（分块 + 嵌入）、删除文档并做**清除验证**（用被删内容的签名探测剩余索引，残留即报告）、列出

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-20"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 34, 35, 36, 35, 35]
```

2026-11-21 30 → 2026-12-20 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `42c0f936c80a` · [字段定义](../../DATASET.md)*
