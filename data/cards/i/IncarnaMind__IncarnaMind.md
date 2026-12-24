# IncarnaMind/IncarnaMind

⭐ 863 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**桌面端事实核查库：逐句核对 AI 写出的内容与你的文件**

面向 macOS/Windows/Linux 的开源桌面应用，将用户文件统一为可搜索的 Library（支持 PDF/Word/Excel/PowerPoint 等），接入 Claude Code 等外部 agent 或自有 key/本地模型后，AI 产出的内容以 Note 形式写入并逐句与源文件比对：不吻合的句子被标注并给出对应页码与引文定位；表格数字在本地重算并展示过程；另含本地会议转录、Word 往返编辑与八种引注样式导出。无需注册账号，文件留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐句核查 AI 写入内容，标注对应页码并高亮引文
- 整表数字由本地代码重算并展示计算过程
- 接入 Claude Code 等 agent，或使用 ChatGPT 计划/自有 key/本地模型
- 本地会议转录与带说话人引用的笔记

## 适用场景

- 核对 AI 起草的报告、备忘录是否与原始文件一致
- 将本地文件夹作为统一知识库进行检索问答
- 会议转录并生成引用发言人原话的纪要
- 编辑并导出保留未改动部分的 Word 文件

## 场景标签

`AI 助手` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5:  The artifact layer for any agent: what your AI writes, checked against your files.
> L7:  A free, open-source desktop app for macOS, Windows and Linux. Your files in one Library, sorted and searchable, you
> L60: |**Check**|Check a Note, or a PDF, Word file, deck or workbook someone sent you, against your files, sentence by se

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d2b9c3b7079e` · [字段定义](../../DATASET.md)*
