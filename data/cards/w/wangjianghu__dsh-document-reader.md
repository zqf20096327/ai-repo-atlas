# wangjianghu/dsh-document-reader

⭐ 3 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wangjianghu/dsh-document-reader) · [官网](https://github.com/wangjianghu/dsh-document-reader#readme) · 个人维护 · 中文 README

**DSH 的文档阅读与 Markdown 笔记面板插件**

面向 DeepSeek Harness（DSH）的插件，在独立面板中打开本地 PDF、DOCX、EPUB、Office 与 Markdown 文件，提供大纲导航、文内检索、所见即所得 Markdown 编辑、笔记库管理（双链、反链、标签筛选、待办聚合）与本地历史版本恢复。AI 集成部分包括 doc_reader 与 note 两个 agent 工具、当前文档大纲注入对话上下文、选中文字 AI 改写与翻译。历史版本按 30 天/每篇 50 版/全库 2,000 条或 128 MiB 上限保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- doc_reader 工具让助手读取、检索本地文档，note 工具按会话确认写入笔记
- 所见即所得 Markdown 编辑以字节级拼接实现无损编辑
- 本地历史版本：30 天窗口、每篇 50 版、全库 2,000 条或 128 MiB 上限
- 读取 PDF/DOCX/EPUB/Office，Office 经 DSH 捆绑的 LibreOffice 引擎转换

## 适用场景

- 在 DSH 对话旁打开并阅读本地文档，引用原文到聊天
- 把 AI 回答连同出处摘录存入笔记库
- 管理带双链、标签与待办的 Markdown 笔记库
- 借助历史版本找回被覆盖或删除前的笔记正文

## 场景标签

`知识库管理` `文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: A document & image reader panel — and a Markdown notes editor — for DeepSeek Harness (DSH). Open local files in a re
> L113: **Work with AI**
> L115: - `doc_reader` agent tool: the assistant reads, outlines and searches local documents in any supported format.

## 星数曲线

```mermaid
xychart-beta
    title "wangjianghu/dsh-document-reader 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ea1a07a25f84` · [字段定义](../../DATASET.md)*
