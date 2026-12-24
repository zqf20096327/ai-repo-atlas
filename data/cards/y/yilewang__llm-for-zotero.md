# yilewang/llm-for-zotero

⭐ 3,812 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/yilewang/llm-for-zotero) · [官网](https://yilewang.github.io/llm-for-zotero) · 个人维护 · 中文 README

**在 Zotero 阅读器内提问、总结论文并管理文献库的 LLM 插件**

以 Zotero 插件（.xpi）形式将大语言模型接入 Zotero 阅读器：可在侧边栏对当前 PDF、选中文本、图片截图与上传文档提问，生成带引文的回答并点击跳转原文，保存回答与笔记到 Zotero 或本地 Markdown 目录（Obsidian/Logseq）。支持多种 provider 协议（responses_api、openai_chat_compat、anthropic_messages、gemini_native）与本地 OpenAI 兼容模型。Agent Mode（默认关闭，beta）提供约 30 个工具，可搜索/读取库、改元数据与标签、导入文献、写笔记，写入需确认且可撤销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引文可点击跳回 PDF 原文段落，多论文可用 / 命令交叉引用
- Agent Mode 提供读库/写库/文献发现/文件脚本等工具，写入可确认可撤销
- 支持 API key、本地 OpenAI 兼容模型、WebChat、Codex App-Server、Claude Code 多种后端
- 笔记保存到 Zotero 内部或本地 Markdown 目录，使用 Pandoc 引用语法

## 适用场景

- 读 PDF 时直接向模型提问并保存带引文的研究笔记
- 让 Agent 批量整理文献库的标签与元数据
- 通过 OpenAlex/arXiv/Europe PMC 查找相关论文并导入 Zotero

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: **LLM-for-Zotero** brings Large Language Models into the Zotero reader, so
> L47: - Enable Agent Mode for library-wide read, search, tagging, metadata, import,
> L219: When enabled, the LLM can act on your Zotero library with read tools, write

## 星数曲线

```mermaid
xychart-beta
    title "yilewang/llm-for-zotero 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3591 --> 3823
    line [3610, 3627, 3631, 3642, 3643, 3659, 3673, 3684, 3697, 3706, 3712, 3714, 3723, 3738, 3739, 3743, 3746, 3756, 3763, 3770, 3772, 3774, 3782, 3791, 3799, 3804]
```

2026-11-25 3,610 → 2026-12-24 3,804（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `0e78af16b3ce` · [字段定义](../../DATASET.md)*
