# Serin-srk/adaptive-chunking-lab

⭐ 7 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Serin-srk/adaptive-chunking-lab) · 个人维护 · 中文 README

**面向 RAG 的文档结构感知切块工具：按文件类型与内容块选切法并检索证据**

基于 Docling 构建的 Python 工具：将 PDF、Word、PowerPoint、Excel、网页、扫描件转为结构树后按块类型（表格、条款、列表、图、公式）应用各自的切分规则，并自带质检与失败重切、回退机制；每个 chunk 记录页码/单元格来源及选法原因。附带 search.py 以 BGE-M3 嵌入返回承载证据的 chunk（≤2000 token），不生成答案。AI 修正 OCR/公式/图片为可选项，默认关闭时全本地运行、无遥测；可选自己的 API key、已有 AI 应用或 OpenAI 格式地址的本地模型。需 uv 与 Python 3.13，首次运行下载约 1 GB 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按表格/条款/列表/图/公式等块类型分别应用切分规则，表格与标题不分离
- 嵌入小块检索、发送完整单元的双文本设计（embed/send，2000 token 预算）
- 内置质检、重切与回退链（adaptive→两层→固定 256 token），记录选法原因与质量报告
- 可选 AI 修正扫描页/公式/图片：支持自己的 API key、Claude Code/Codex 任务文件夹、OpenAI 格式地址

## 适用场景

- 把表格、条款类文档切成结构完整的 RAG chunk
- 对扫描件和韩文文档做 OCR 后的文本修正与检索
- 让英文问题命中同一规则的韩文副本（BGE-M3 跨语检索）
- 只要切块结果、检索接入自己的系统（嵌入选 none）

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L1: Adaptive Chunking Lab: chunks each document by its structure, then retrieves the evidence
> L12: It also searches them: ask `scripts/search.py` a question and it returns the chunks that hold the answer's evidence
> L90: For each document, Docling turns the file into a structured tree. Adaptive Chunking Lab groups that tree into block

## 星数曲线

```mermaid
xychart-beta
    title "Serin-srk/adaptive-chunking-lab 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-16 6 → 2026-12-31 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `83e03d8b0586` · [字段定义](../../DATASET.md)*
