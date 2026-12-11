# luumlabs/aula

⭐ 102 · TypeScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/luumlabs/aula) · [官网](https://github.com/luumlabs/aula/releases/latest) · 个人维护

**面向学生的本地 AI 学习应用：把课程资料变成课程、卡片与模拟考**

开源（AGPL-3.0）的桌面学习应用，支持 Windows/macOS/Linux 及 Android 远程访问。可从 PDF、幻灯片、录音或 Moodle/Canvas/Blackboard 等平台拉取资料，由 AI agent 生成课程、练习、FSRS 间隔重复闪卡和限时模拟考，并输出可打印的学习指南与错题本。AI 后端可选：Claude/ChatGPT 订阅、API key、或本地 llama.cpp/Ollama/LM Studio 模型（推荐 Qwen4-35B-A3B）。无账号、无追踪，数据存本地。当前处于 early access。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI agent 从课程资料生成课程、练习、闪卡与模拟考
- FSRS 间隔重复与错题重现（1/3/7/16/35 天）
- 支持 Moodle、Canvas、Blackboard、Google Classroom 等平台取材
- 本地模型离线运行（llama.cpp/Ollama/LM Studio）或接入已有订阅

## 适用场景

- 把课堂讲义和幻灯片整理成课程并生成复习闪卡
- 按真实考试的题型、时长和分值做限时模拟考
- 无网络环境下用本地模型离线学习
- 从学校 Moodle/Canvas 平台自动汇总课程材料

## 场景标签

 · 领域:教育/学习工具

## 证据(README 行号)

> L7:  Turn your class notes into lessons, flashcards and timed mock exams. Aula is a free, open-source study app for
> L82: - **Your AI, or a free one that runs offline.** The Claude or ChatGPT subscription you already pay for, an API key,
> L141: **Run Qwen4-35B-A3B locally.** In *Settings → Your AI*, choose the recommended model to let Aula install the engin

## 星数曲线

```mermaid
xychart-beta
    title "luumlabs/aula 星数(近 20 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 35 --> 108
    line [41, 52, 54, 59, 65, 66, 67, 68, 71, 72, 74, 75, 79, 82, 83, 85, 87, 95, 102, 102]
```

2026-11-12 41 → 2026-12-11 102（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3016b8362422` · [字段定义](../../DATASET.md)*
