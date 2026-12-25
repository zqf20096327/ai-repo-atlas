# Rimagination/easyrag

⭐ 9 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Rimagination/easyrag) · 个人维护 · 中文 README

**本地文献库 Agentic RAG 插件：AI 检索并给出可回跳 PDF 原页的引文**

面向 Zotero、EndNote、Obsidian 及本地文件夹的 Agentic RAG 插件，在 Windows x64 + Codex 环境验证。检索在本机完成，Agent 根据问题决定检索策略：按节阅读（恢复 PDF 书签层级）、按 DOI 或页码定位、混合检索、跨篇对照与缺项补查，答案附直达原页的引文，点击可高亮原文对应行。支持把证据整理成表并导出 Word/Markdown/HTML，已保存结论在资料更新后可复核；云端问答会把问题与摘录发给模型服务商，可配置本地问答。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 页级引文：点击引文高亮 PDF 原页对应内容
- Agent 自主选读章节，恢复 PDF 书签层级按节阅读
- 本地检索，支持本地问答与云端问答两种模式
- 证据整理成表，导出 Word/Markdown/HTML

## 适用场景

- 在 Zotero/Obsidian 文献库中提问并核对原页
- 跨多篇论文对比样本量、纳入标准等指标
- 把多篇论文的证据列表写成综述段落
- 敏感资料本地检索，避免上传全文

## 场景标签

`RAG` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L18: EasyRAG 是一款面向本地文献库的开源 **Agentic RAG** 插件。论文、报告和笔记只需接入一次，换个对话也能继续查。
> L20: 你的 AI 助手（Agent）根据问题决定怎么查、读哪些章节、证据不足时还要补查什么。EasyRAG 在本机检索、核对原文，并提供直达原页的引文。
> L24: 可接入文件夹、Zotero、EndNote、Obsidian 等。已在 **Windows x64 + Codex** 上验证安装。其他客户端通过 MCP 接入

## 星数曲线

```mermaid
xychart-beta
    title "Rimagination/easyrag 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-21 9 → 2026-12-25 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dfe99c666149` · [字段定义](../../DATASET.md)*
