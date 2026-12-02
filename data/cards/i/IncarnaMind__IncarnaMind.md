# IncarnaMind/IncarnaMind

⭐ 862 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**桌面文档核验应用：AI 写的每句话对照你的文件逐句核查**

开源桌面应用（macOS/Windows/Linux），把用户文件组织为 Library，接入 Claude Code 等 agent 或自带助手向文件提问与撰写 Note；核心机制是对 Note 或外部文档逐句对照源文件标记支持情况，引用可一键打开对应页面，表格数字在本机重算并展示过程。另支持会议本机转录、Word 编辑导出与八种引用格式。限制：不联网模型时提问与核查不可用，文件本身的错误无法被检出，Intel Mac 不支持。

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

- 逐句对照源文件的核查机制，标记需人工确认的句子并定位页面
- 整表汇总数字由本机代码重算并展示计算过程
- 接入 Claude Code 等 agent，也可用 ChatGPT 计划、自有 key 或本地模型
- 支持 PDF/Word/PowerPoint/Excel 读取、会议本机转录与 Word 导出

## 适用场景

- 让 Claude Code 依据我的文件撰写备忘录并逐句核查出处
- 审阅他人发来的 PDF/Word/表格，核对每个论断与图表
- 会议实时转录并生成标注发言出处的纪要
- 本地管理文献与文档，引用直达原文页面

## 场景标签

`AI 助手` `文档问答` `知识库管理` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7:  A free, open-source desktop app for macOS, Windows and Linux. Your files in one Library, sorted and searchable, you
> L57: |**Check**|Check a Note, or a PDF, Word file, deck or workbook someone sent you, against your files, sentence by se

## 星数曲线

```mermaid
xychart-beta
    title "IncarnaMind/IncarnaMind 星数(近 12 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-02"]
    y-axis "stars" 842 --> 863
    line [847, 848, 843, 856, 857, 858, 860, 859, 860, 861, 862, 862]
```

2026-10-30 847 → 2026-12-02 862（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `360d4daa2588` · [字段定义](../../DATASET.md)*
