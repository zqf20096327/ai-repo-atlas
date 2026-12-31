# ValeraZSD/terramentor

⭐ 13 · JavaScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ValeraZSD/terramentor) · [官网](https://terramentor.com) · 个人维护

**开源 AI 导师桌面应用：按目标或资料生成课程并安排复习**

桌面应用（Windows/macOS/Linux），用户给出学习目标、期限或 PDF/Word/网页/YouTube 等材料，由用户接入的模型起草课程、撰写课程、图表与题目；应用按截止日期排期，要求通过每个主题的掌握性测验，并用 FSRS-7 安排间隔复习。无账号、无遥测，数据存于本地 SQLite；模型按用户自己的 key 计费，也可通过 Ollama 等在本机运行。界面支持二十种语言，可配对手机在浏览器使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型生成课程、动画图示与题目，应用侧决定进度、通过线与复习时间
- FSRS-7 间隔复习调度，随复习数据拟合个人参数
- Anki 牌组双向导入导出（含媒体与复习历史）
- Atlas 图谱按语义组织主题，依赖额外嵌入模型

## 适用场景

- 从零开始为某个截止日期（如考试）生成并跟进一套课程
- 用自己的 PDF、笔记或 YouTube 视频生成课程和闪卡
- 用本地模型（Ollama 等）离线学习并保留数据在本机

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L15: Tell Terramentor what you want to learn and by when. The model you connect drafts the course
> L150: ## The model is the teacher
> L141: their answer keys before you start. The app itself, with no model involved, decides what you see

## 星数曲线

```mermaid
xychart-beta
    title "ValeraZSD/terramentor 星数(近 6 点)"
    x-axis ["2026-10-24", "2026-12-14", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 14
    line [4, 10, 11, 12, 13, 13]
```

2026-10-24 4 → 2026-12-31 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `a60c3ad2436b` · [字段定义](../../DATASET.md)*
