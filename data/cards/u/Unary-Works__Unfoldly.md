# Unary-Works/Unfoldly

⭐ 10 · Python · Apache-2.0 · 推送 2026-05-18 · [GitHub](https://github.com/Unary-Works/Unfoldly) · [官网](https://www.unfoldly.io/) · 组织维护 · 中文 README

**本地运行的 macOS 文件语义搜索桌面应用：用描述找文件**

面向 macOS 的本地优先桌面应用（Tauri 打包，beta），索引用户选定的本地文件（文档/表格/幻灯片/图片/音频/视频等），支持按含义而非文件名搜索，并可对找到的文件追问（摘要、对比、提取要点、与文件夹对话）。索引、嵌入、转录在本地完成，模型通过 llama.cpp 运行本地 GGUF 文本与视觉模型，向量存储用 ChromaDB，检索含嵌入、词法搜索、重排与来源过滤。安装方式为签名公证的 macOS 安装包，另提供源码构建流程；卸载提供清理脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按含义/记忆描述搜索本地文件，覆盖图片、视频时刻、音频转录等内容
- 检索到文件后可在上下文中追问：摘要、对比、提取要点、与文件夹对话
- 全部工作流本地运行，仅联网下载模型与更新，个人文件内容不上传
- 模型注册表支持 GGUF 文本与视觉-语言模型，检索用 ChromDB 与 BGE 系列嵌入/重排

## 适用场景

- 忘记文件名时用一句描述找回本地照片、视频或录音
- 对大量 PDF、截图、笔记做语义搜索并追问内容
- 在不上传个人文件的条件下在本机使用 AI 搜索

## 场景标签

`语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: **Find any file, even when you forgot its name.**
> L96: - **Search by memory**: find files by what you remember, not just filenames or exact keywords.
> L100: - **Run locally**: the whole search workflow is designed to run on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "Unary-Works/Unfoldly 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c644cd5f9f17` · [字段定义](../../DATASET.md)*
