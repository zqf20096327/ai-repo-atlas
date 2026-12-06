# filippostanghellini/DocFinder

⭐ 40 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/filippostanghellini/DocFinder) · [官网](https://filippostanghellini.github.io/DocFinder/) · 个人维护

**本地文档语义搜索与问答应用，数据不出机器**

本地优先的文档语义搜索工具：对 PDF、Office、EPUB、邮件、音视频等多种格式建语义嵌入索引存于 SQLite，支持跨文档提问并生成带编号引用的本地回答，可定位到页码/行/时间戳。内置离线 OCR、监视文件夹自动同步、标签收藏与笔记管理。可接入任意 OpenAI 兼容服务器分别选择嵌入与对话模型；索引运行可标记 100% 隐私模式，拒绝远程 LLM。提供 macOS/Windows/Linux 安装包及源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多格式文档语义索引存于 SQLite，含离线 OCR
- 带编号引用的本地问答，可跳转原文位置
- 可接入任意 OpenAI 兼容服务器，嵌入与对话模型独立选择
- 100% 隐私模式：标记后的文档禁止远程 LLM 参与聊天

## 适用场景

- 在个人文档库中语义搜索并按引用核查出处
- 离线环境检索扫描版 PDF
- 搭建本地 RAG 私有知识库

## 场景标签

`语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L12:  Local-first semantic search for your documents.
> L19: - **Ask your library** — one question across every indexed document, answered locally with numbered citations that 
> L24: - **Bring your own models** — connect any OpenAI-compatible server and choose embedding and chat models independent

## 星数曲线

```mermaid
xychart-beta
    title "filippostanghellini/DocFinder 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-18", "2026-11-30", "2026-12-06"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 40, 40]
```

2026-11-06 35 → 2026-12-06 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `60f6d3116889` · [字段定义](../../DATASET.md)*
