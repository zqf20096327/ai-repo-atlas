# PerryLink/dsh-library

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的本地文档检索库插件：带引用编号、可逐条核验**

面向 DeepSeek Harness 的社区插件，把本地 md/txt 文档按路径导入、滑窗切片后写入宿主存储域（JSON/SQLite），提供 library_add/remove/list、library_search（BM25+语义 RRF 融合、MMR 重排、相关性过滤、最强切片钉首尾）、library_cite_check 逐条核验 [n] 引用与 library_diagnose 诊断。默认嵌入为确定性哈希，零模型下载、零网络请求；需要更强语义时可配置 Ollama、OpenAI 兼容端点或任意子进程嵌入。仅支持 md/txt，无 PDF/docx 抽取。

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

- 混合检索管线：BM25+语义 RRF 融合、MMR 重排、中段丢失规避
- library_cite_check 用模糊词面+语义相似度双重核验 [n] 引用
- 删除带清除验证探针，对剩余索引探测残留并如实报告
- 默认哈希嵌入零下载零网络，可选 Ollama/OpenAI 兼容端点/子进程嵌入

## 适用场景

- 让 agent 查询本地文档并输出带 [n] 编号的引用
- 对 agent 回答中的引用逐条核验真伪
- 离线、无网络环境下给 agent 搭建可审计的文档知识库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的本地文档知识库：按路径导入、滑窗切片、本地嵌入，混合检索返回带、`[n]` 标记的结果页，引用和删除都有可验证的落点。
> L40: `dsh-library` 把你的 md/txt 文档变成 agent 可查询的本地知识库。`library_add` 按路径读入文档、做滑窗切片并写入宿主的 `dsh_library` 存储域，内容 + 嵌入器 + 分块参数都没
> L84: - **`library_search`** —— **BM25 + 语义倒数排名融合**（默认；`search.fusion: weighted` 保留旧 hybridWeight），可审计的**中英查询桥**，最大边际相关多样

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-09"]
    y-axis "stars" 25 --> 37
    line [26, 27, 28, 30, 31, 32, 33, 34, 35, 36]
```

2026-11-10 26 → 2026-12-09 36（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a35a7daf7c34` · [字段定义](../../DATASET.md)*
