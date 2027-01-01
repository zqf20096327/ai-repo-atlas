# Git-Ganesh123/LocalHeart

⭐ 6 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Git-Ganesh123/LocalHeart) · [官网](https://git-ganesh123.github.io/LocalHeart/) · 个人维护

**面向普通用户的本地 LLM 桌面客户端：选型、下载、离线对话**

基于 Tauri（React + TypeScript 界面、Rust 核心）的桌面应用，覆盖 Mac（Apple 芯片/Intel）、Windows、Linux。启动时检测本机配置并提示哪些模型可流畅运行，用户从 Hugging Face 与 Ollama 库搜索并下载模型后即可离线对话；设置项以通俗滑杆呈现（想象力、回答长度、记忆）。附加功能包括多模型同题对比、文件投喂、分享模型、eco mode、family mode。聊天记录存本地文件，无账号、无遥测；开发者可通过 setup 脚本与 npm 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载前检测本机配置并匹配可流畅运行的模型
- 聚合 Hugging Face 与 Ollama 库的一站式模型搜索下载
- 通俗滑杆设置与两模型同题对比
- 离线模式单开关切断全部外联，聊天仅存本地

## 适用场景

- 在个人电脑上离线运行本地大模型对话
- 不想处理技术术语地挑选适合自己硬件的模型
- 对隐私有要求、希望聊天数据不出本机

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: - **Know what fits.** It checks your computer and shows which AIs run great, before you download.
> L26: Why LocalHeart. Picks what fits: checks your computer and shows which AIs run great. Any AI, one search: all of Hug

## 星数曲线

```mermaid
xychart-beta
    title "Git-Ganesh123/LocalHeart 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-25 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0c7a411b0675` · [字段定义](../../DATASET.md)*
