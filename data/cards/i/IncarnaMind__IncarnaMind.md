# IncarnaMind/IncarnaMind

⭐ 863 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**桌面应用：核验 AI agent 写入内容是否与本地文件相符**

面向 macOS、Windows 和 Linux 的免费开源桌面应用（Apache-2.0），将 Claude Code 等 agent 接入本地文件库，agent 写入的每句话和图表逐条对照源文件核验，标出需复核处并一键跳转来源页。支持读取本地 PDF/Word/PowerPoint/Excel、本地会议转录、Word 编辑导出与多格式引文，提供内置助手供无 agent 用户使用。文件保留在本地，仅问题按需发送给所连 AI。当前为未签名的测试构建，公开 alpha 计划于 2027 年初开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐句核验 agent 写入内容，标记需复核句子并跳转来源页
- 图表以数字比对，整表汇总由本地代码重算并展示过程
- 读取本地 PDF/Word/PowerPoint/Excel，会议在本机转录
- 无需账号，支持连接已有 agent、ChatGPT 计划、自有密钥或本地模型

## 适用场景

- 让 Claude Code 起草文档并逐句核对是否忠于原始资料
- 管理大量 PDF 并对所有文档批量提问、每页附引文
- 会议实时转录并生成注明发言人的笔记
- 编辑并导出 Word 文件，附脚注引文

## 场景标签

`AI 助手` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5:  The artifact layer for any agent: what your AI writes, checked against your files.
> L58: |**Your AI writes here**|Connect Claude Code or another agent to all your Documents, or the Folders you choose. Wha
> L59: |**Check**|Check a Note, or a PDF, Word file, deck or workbook someone sent you, against your files, sentence by se

## 星数曲线

```mermaid
xychart-beta
    title "IncarnaMind/IncarnaMind 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 859 --> 864
    line [860, 861, 862, 863, 862, 861, 862, 863, 863]
```

2026-11-24 860 → 2026-12-23 863（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0df1a605dbf0` · [字段定义](../../DATASET.md)*
