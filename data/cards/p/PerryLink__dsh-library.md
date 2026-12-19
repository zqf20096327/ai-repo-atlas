# PerryLink/dsh-library

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供本地文档知识库的 RAG 插件**

DeepSeek Harness 的社区插件（与官方无关），把本地 Markdown、纯文本、PDF、Word 文档按路径导入、滑窗切片并嵌入后写入宿主存储域（JSON 或 SQLite 后端），提供 library_add/remove/list/search、引用逐条核验与索引诊断等工具面。检索采用 BM25+语义 RRF 融合、MMR 多样性重排、相关性过滤与最强切片钉首尾，结果带 [n] 来源标记并可注入调用 agent。默认用确定性哈希嵌入，零模型下载、零网络请求；可配置外部子进程、本地 Ollama 或 OpenAI 兼容端点获得更强语义。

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

- library_search 混合检索：BM25+语义 RRF 融合、MMR 重排、相关性过滤、中段丢失规避
- library_cite_check 用模糊词面+语义相似度双重核验答案中的 [n] 引用
- library_remove 用确定性签名探测残留索引并如实报告清除判定
- 默认哈希嵌入零下载零网络，支持 ollama/外部命令/OpenAI 兼容端点可选

## 适用场景

- 让 agent 检索并引用我本地 docs 目录里的规范和笔记
- 核查 AI 回答中的引用编号是否真有出处
- 在断网或无 GPU 环境下给 agent 搭一个本地知识库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **把本地 Markdown、纯文本、PDF 与 Word 文档变成带引用编号、可逐条核验的检索库。**
> L42: `dsh-library` 把你的 Markdown、纯文本、PDF 与 Word 文档变成 agent 可查询的本地知识库。`library_add` 按路径读入文档（PDF/docx 先抽取文本）、做滑窗切片并写入宿主的 `d
> L251: |Harness|DeepSeek Harness `dsh-v0.3.0-rc.1`（2026-12-12 已核验；`engines.dsh` `>=0.2.1-0 <0.4.0-0 \|\|>=0.2.2-0 <0.4.0-

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-19"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 34, 35, 36, 35, 35]
```

2026-11-20 30 → 2026-12-19 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ca0f496b9f37` · [字段定义](../../DATASET.md)*
