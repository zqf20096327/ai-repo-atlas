# yilewang/llm-for-zotero

⭐ 3,714 · TypeScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/yilewang/llm-for-zotero) · [官网](https://yilewang.github.io/llm-for-zotero) · 个人维护

**让研究者在 Zotero 内直接与文献对话、做笔记的 LLM 插件**

以 Zotero 插件（.xpi）形式安装的文献研究助手：在 Zotero 阅读器侧边栏中与当前 PDF、选中文本、图表截图或上传文件对话，回答带可点击引用并可跳回原文段落；支持多论文对比、摘要、把答案保存为 Zotero 笔记或写入本地 Markdown 目录（Obsidian/Logseq），笔记使用 Pandoc 引用语法。可选开启 Agent 模式（默认关闭），通过读/写工具执行库内检索、打标签、改元数据、导入文献等操作，写入需确认且可撤销。需自行配置 provider 的 base URL、key 与模型。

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

- 与当前 PDF、选中文本、图表截图及上传文档（PDF/DOCX/PPTX/TXT/Markdown）对话
- 引用可点击跳回原文段落，支持多论文以 / 斜杠命令交叉引用
- Agent 模式提供约 30 类工具：文献库读写、OpenAlex/arXiv/Europe PMC 检索、Tavily 网页搜索、写入确认与撤销
- 笔记写入 Zotero 或本地 Markdown 目录，保留引用、高亮与图片占位符

## 适用场景

- 读论文时直接向 PDF 提问并生成带引用的摘要
- 把论文笔记整理进 Obsidian/Logseq 知识库
- 在 Zotero 中对比多篇论文并导入相关文献
- 让 Agent 批量打标签、整理文献库元数据

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: **LLM-for-Zotero** brings Large Language Models into the Zotero reader, so
> L43: - Get grounded answers with citations that jump back to the source passage.
> L210: ## Agent Mode (beta)

## 星数曲线

```mermaid
xychart-beta
    title "yilewang/llm-for-zotero 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3369 --> 3745
    line [3400, 3525, 3542, 3545, 3550, 3556, 3560, 3570, 3577, 3582, 3585, 3592, 3597, 3605, 3608, 3610, 3627, 3631, 3642, 3643, 3659, 3673, 3684, 3697, 3706, 3712, 3714]
```

2026-11-07 3,400 → 2026-12-07 3,714（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `3c1b003d862b` · [字段定义](../../DATASET.md)*
