# yilewang/llm-for-zotero

⭐ 3,643 · TypeScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/yilewang/llm-for-zotero) · [官网](https://yilewang.github.io/llm-for-zotero) · 个人维护 · 中文 README

**让科研人员在 Zotero 内直接对文献提问、总结并管理笔记的 AI 插件**

一个 Zotero 插件，将 LLM 接入 Zotero 阅读器：对当前 PDF、选中文本、图表、截图或上传文档进行问答，生成带跳转源文引用的回答，支持多篇论文对比与外部文件作为上下文。后端可配置 API key、本地 OpenAI 兼容模型、ChatGPT WebChat、Codex App-Server 或 Claude Code。可选开启 Agent Mode（beta），对文献库执行读/写工具操作，写入需确认且可撤销；笔记可保存到 Zotero 或本地 Markdown 目录（如 Obsidian、Logseq）。安装方式为从 Releases 下载 .xpi 并在 Zotero 内安装。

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

- 带源文引用跳转的论文问答与选中文本解释
- Agent Mode 提供库内读写、文献发现、笔记、撤销等约 30 个工具
- 支持多种协议后端：responses_api、openai_chat_compat、anthropic_messages、gemini_native
- 笔记导出为 Markdown，兼容 Obsidian/Logseq 与 Pandoc 引用语法

## 适用场景

- 在 Zotero 里直接向 PDF 提问并核对引用出处
- 让 Agent 批量打标签、整理元数据和导入文献
- 把论文总结自动写成 Obsidian/Logseq 笔记
- 跨多篇论文做对比阅读

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: **LLM-for-Zotero** brings Large Language Models into the Zotero reader, so
> L47: - Enable Agent Mode for library-wide read, search, tagging, metadata, import,
> L83: The plugin supports multiple provider protocols, including `responses_api`,

## 星数曲线

```mermaid
xychart-beta
    title "yilewang/llm-for-zotero 星数(近 27 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 3376 --> 3667
    line [3420, 3431, 3441, 3451, 3458, 3464, 3469, 3400, 3525, 3542, 3545, 3550, 3556, 3560, 3570, 3577, 3582, 3585, 3592, 3597, 3605, 3608, 3610, 3627, 3631, 3642, 3643]
```

2026-10-27 3,420 → 2026-11-29 3,643（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `00899af093e6` · [字段定义](../../DATASET.md)*
