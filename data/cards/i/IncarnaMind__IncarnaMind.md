# IncarnaMind/IncarnaMind

⭐ 862 · TypeScript · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**桌面端 AI 产出核查库：逐句对照你的文件验证 AI 写作**

开源桌面应用（macOS/Windows/Linux），将用户的文件集中为可检索的 Library，连接 Claude Code 等外部 agent 或自备 key/本地模型，把 AI 写入的 Note 逐句对照源文件核查，标注需要人工查看的句子并附决定性页面；表格数字在本机重算并展示过程。另支持会议本机转写、Word 保留原样编辑与八种引用样式导出、arXiv/Zotero 等文献检索。核查只比对文本与本地文件，文件本身的错误不会被查出；测试版未签名，公开 alpha 定于 2027 年初。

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

- 逐句核查 AI 写入内容，标注页面出处与支持状态
- 表格数字由本机代码重算并展示计算过程
- 本地读取 PDF/Word/PowerPoint/Excel 并带页码引用问答
- 支持 MCP 服务器与 SKILL.md 技能接入

## 适用场景

- 让 Claude Code 等代理依据本地文件撰写备忘录并逐句核验
- 对收到的 PDF/Word/表格做逐句事实核查
- 会议实时转写并生成标注发言人的引用笔记
- 本地文献库管理与引用导出

## 场景标签

`文档问答` `知识库管理` `科研工具` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7:  A free, open-source desktop app for macOS, Windows and Linux. Your files in one Library, sorted and searchable, you
> L57: |**Check**|Check a Note, or a PDF, Word file, deck or workbook someone sent you, against your files, sentence by se
> L61: |**Write and analyse**|No agent? IncarnaMind's own assistant drafts, charts spreadsheets and asks many documents th

## 星数曲线

```mermaid
xychart-beta
    title "IncarnaMind/IncarnaMind 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29"]
    y-axis "stars" 842 --> 863
    line [847, 848, 843, 856, 857, 858, 860, 859, 860, 861, 862]
```

2026-10-27 847 → 2026-11-29 862（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `792b827ef686` · [字段定义](../../DATASET.md)*
