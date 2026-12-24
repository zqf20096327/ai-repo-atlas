# IncarnaMind/IncarnaMind

⭐ 863 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**面向 agent 的桌面文档层：核验 AI 写作与文件出处**

开源桌面应用（macOS/Windows/Linux），将用户文件集中为可搜索的 Library，接入 Claude Code 等 agent 或自有 key 后，对 AI 写入的每个句子、图表逐句对照原文核验，标记需人工查看处并一键交付 AI 修改；支持 PDF/Word/PPT/Excel 原位读取与引用、本机会议转录、Word 编辑导出。当前为未签名的预发布测试构建，公开 alpha 计划于 2027 年初开放；苹果 Intel 芯片不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐句核验 AI 写作与文件出处，引用可定位到原页并高亮
- 连接 Claude Code 等 agent，或使用自有 key / ChatGPT 套餐 / 本地模型
- 本机完成会议转录与表格数字重算
- 支持搜索 OpenAlex、arXiv、PubMed 及 Zotero/BibTeX 文献导入

## 适用场景

- 让 AI 基于本地文件撰写备忘录并逐句核对事实
- 为客户文档做带引用的问答与批注
- 会议实时转录并生成注明发言人的纪要

## 场景标签

`AI 助手` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5:  The artifact layer for any agent: what your AI writes, checked against your files.
> L60: |**Check**|Check a Note, or a PDF, Word file, deck or workbook someone sent you, against your files, sentence by se
> L119: - **Which AI can I use?** Connect an agent you already use, such as Claude Code; docs/agents.md lists the others.

## 星数曲线

```mermaid
xychart-beta
    title "IncarnaMind/IncarnaMind 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 859 --> 864
    line [860, 861, 862, 863, 862, 861, 862, 863, 863]
```

2026-11-25 860 → 2026-12-24 863（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4864694a7e9c` · [字段定义](../../DATASET.md)*
