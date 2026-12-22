# IncarnaMind/IncarnaMind

⭐ 863 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**桌面应用：AI 写入的内容逐句对照你的文件核验并标注出处**

面向 macOS/Windows/Linux 的开源桌面应用（Apache-2.0），将用户文件集中在 Library 中原地读取，支持接入 Claude Code 等已有 agent 或自带助手，AI 生成的内容以 Note 形式写入，每句话对照源文件逐句核验，未完全支持的句子标注原因并可一键交给 AI 修改；图表按数字重算并在本机展示计算过程。另提供会议实时转录、Word 编辑导出（八种引文格式脚注）、文献检索导入等功能。公开 alpha 计划 2027 年初开放，测试构建未签名，Intel Mac 不受支持。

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

- 逐句对照源文件核验 AI 写入内容，标注判定页码与原因
- 表格数值在本机用代码重算，展示计算过程
- 支持接入 Claude Code/Codex/OpenCode 等 agent，也可使用自有 ChatGPT 套餐、自有 API key 或本地模型
- Word 编辑保留未改动部分，导出支持八种引文格式脚注

## 适用场景

- 让 Claude Code 基于我的文档写备忘录，再逐句核验引用是否成立
- 对收到的 PDF/Word/Excel 文件对照自己的资料做事实核查
- 本地会议转录并生成标注发言人的会议纪要

## 场景标签

`AI 助手` `文档问答` `知识库管理` `科研工具` · 领域:对话与助手

## 证据(README 行号)

> L5:  The artifact layer for any agent: what your AI writes, checked against your files.
> L57: |**Check**|Check a Note, or a PDF, Word file, deck or workbook someone sent you, against your files, sentence by se
> L61: |**Write and analyse**|No agent? IncarnaMind's own assistant drafts, charts spreadsheets and asks many documents th

## 星数曲线

```mermaid
xychart-beta
    title "IncarnaMind/IncarnaMind 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 859 --> 864
    line [860, 861, 862, 863, 862, 861, 862, 863, 863]
```

2026-11-23 860 → 2026-12-22 863（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cc174184ead1` · [字段定义](../../DATASET.md)*
