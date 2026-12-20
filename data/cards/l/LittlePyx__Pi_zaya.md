# LittlePyx/Pi_zaya

⭐ 102 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/LittlePyx/Pi_zaya) · [官网](https://github.com/LittlePyx/Pi_zaya/releases) · 个人维护 · 中文 README

**面向本地学术文献库的循证阅读助手：检索、溯源引用**

以本地 PDF 学术库为核心的阅读助手：将 PDF 转为带页码锚点的 Markdown 并建立结构化索引，基于 BM25（可选本地稠密检索混合）返回带证据的问答，支持引用溯源、来源卡片与文献篮管理。默认仅使用本地文献作答，模型知识与联网搜索需逐会话显式允许且仅在本地证据不足时补充。产品入口为 FastAPI + React，Windows 提供 beta 安装包与便携包，内置 Python 运行时，无自动更新，答案生成依赖外部配置的模型 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 带页锚点的 PDF→Markdown 转换与断点续转
- Research Agent 默认执行规划、证据充分性与句级引用支持检查
- BM25 为默认检索路径，显式开启后可本地混合稠密检索（约 286 MiB 组件）
- agent_trace 输出计划、工具调用与句级验证的审计对象

## 适用场景

- 对已有本地文献库做跨论文检索与对比问答
- 核实答案对应的原文段落并跳转定位
- 整理带来源的研究笔记与证据矩阵

## 场景标签

`科研工具` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: Pi_zaya is a local-first, evidence-grounded reading assistant for academic PDFs.
> L77: |Evidence-based QA|Searches the indexed library, builds a RAG prompt from retrieved snippets, and returns grounded 
> L104: 4. The Research Agent plans tool calls, checks evidence sufficiency, generates

## 星数曲线

```mermaid
xychart-beta
    title "LittlePyx/Pi_zaya 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-20"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-11-19 102 → 2026-12-20 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c542e27fea68` · [字段定义](../../DATASET.md)*
