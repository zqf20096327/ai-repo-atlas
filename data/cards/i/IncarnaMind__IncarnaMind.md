# IncarnaMind/IncarnaMind

⭐ 862 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**桌面应用：将 AI 写出的内容逐句对照你的文件核验并给出引用**

开源桌面应用（macOS/Windows/Linux），把文件集中为可检索的 Library，连接 Claude Code 等已有 agent 或使用自有 API key/本地模型，让 AI 写出的 Note 逐句对照原始文件核验，标注需人工查看的句子并定位到页面；表格数值由本地代码重算并展示过程。另提供会议本地转录、Word 编辑与八种引用样式导出、arXiv/PubMed 检索与 Zotero 导入。无需账号，文件保留在本机。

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

- 逐句核验机制：标记需查看的句子并一键定位到出处页面
- 整表数字由本地代码重算，卡片展示计算过程
- 接入已有 agent（Claude Code 等）、ChatGPT 计划、自有 key 或本地模型
- Word 编辑导出保留未改动部分，支持 tracked changes 与脚注引用

## 适用场景

- 核查 AI 撰写的备忘录、纪要中每句话是否有文件依据
- 对收到的 PDF/Word/表格文档做逐句事实核对
- 本地管理并跨多个文档提问，每个回答带页面引用
- 会议转录与按发言人引用的笔记生成

## 场景标签

`AI 助手` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L57: |**Check**|Check a Note, or a PDF, Word file, deck or workbook someone sent you, against your files, sentence by se
> L76: Code confirms that every quote a verdict rests on is on its page. "Quote found" means the words are there; whether 
> L7:  A free, open-source desktop app for macOS, Windows and Linux. Your files in one Library, sorted and searchable, you

## 星数曲线

```mermaid
xychart-beta
    title "IncarnaMind/IncarnaMind 星数(近 12 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-01"]
    y-axis "stars" 842 --> 863
    line [847, 848, 843, 856, 857, 858, 860, 859, 860, 861, 862, 862]
```

2026-10-29 847 → 2026-12-01 862（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ffda542fd485` · [字段定义](../../DATASET.md)*
