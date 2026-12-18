# prasanthsasikumar/openclicky

⭐ 78 · C# · MIT · 推送 2026-12-13 · [GitHub](https://github.com/prasanthsasikumar/openclicky) · [官网](https://openclicky.org) · 组织维护

**macOS 开源语音助手：指向屏幕答案、本地听写、任务交给 Codex**

面向 macOS（并有 Linux/Windows 客户端）的语音助手：按住快捷键询问屏幕上的内容，指针从刘海飞出指向答案；按住 fn 任意位置听写，默认用 Apple 本地识别器离线运行，也可接 Sarvam/OpenAI 等云端引擎；复杂任务可交给 Codex agent 执行。支持自备 API key 或免费账号（限额），带 per-app 风格、词典快捷方式、SQLite 历史与刘海岛信息面板。MIT 许可，macOS 14.2+，Apple Silicon 与 Intel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕问答：指针飞出刘海指向答案，支持 Realtime 语音 point_at 工具
- 默认离线听写（Apple 本地识别器），可选 Sarvam/OpenAI/Parakeet 引擎
- Agent 通道：将文件/命令/应用任务交给 OpenAI Codex CLI 执行
- 三层技能库（内置/应用教学/自定义）同时供给语音模型与 agent

## 适用场景

- 在系统设置里问'电池健康在哪'，让指针直接指给你
- 任意应用中按住 fn 语音输入并按应用风格自动整理
- 把'修复/运行'类任务口头交给 Codex agent 处理
- 无手操作环境下用语音进行逐步操作引导

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **Ask your Mac. It shows you where.** Hold ⌃ control + ⌥ option anywhere and ask out loud ("where do I
> L5: fn and talk, and your words are typed where your cursor is, cleaned up in the style of the app in front:
> L7: when it is more than a question, hand the task to a Codex agent. MIT licensed.

## 星数曲线

```mermaid
xychart-beta
    title "prasanthsasikumar/openclicky 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 53 --> 80
    line [55, 56, 57, 58, 62, 63, 65, 66, 68, 69, 70, 72, 74, 75, 76, 78, 78]
```

2026-11-19 55 → 2026-12-18 78（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5fa5ef5f7117` · [字段定义](../../DATASET.md)*
