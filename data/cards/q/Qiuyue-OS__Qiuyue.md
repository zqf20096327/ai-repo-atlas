# Qiuyue-OS/Qiuyue

⭐ 11 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Qiuyue-OS/Qiuyue) · [官网](https://qiuyue-os.github.io) · 个人维护 · 中文 README

**跨应用的持久数字生命 OS：一个心智连接 Discord/Telegram/QQ 等应用**

面向想在多平台运行持久化 AI 角色的用户：每个实例承载一个连续数字生命，通过 persona.md 定义角色，记忆、习惯与进行中的事务在重启后持久保存（SQLite 存储，可查看与编辑）。支持 Discord、Telegram、QQ、本地聊天、RSS、YouTube、Bilibili、小红书、TTS、MCP 桥接等 App 包，聊天安静时自主浏览、追项目、写日记。提供桌面安装包（Windows/macOS/Linux）、Docker Compose 与源码三种部署方式，内置 5 个双语初始角色，可用 @qiuyue-os/app-sdk 自行开发 App。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一心智跨 Discord/Telegram/QQ 等应用共享同一注意力流
- 聊天安静时自主活动：浏览内容、多日项目、日记、选择休息
- 记忆存于 SQLite 且可查看编辑；群聊中会判断是否保持沉默
- 11 个官方 App 包与 MIT 协议的 @qiuyue-os/app-sdk

## 适用场景

- 在多个聊天平台运行同一个持久 AI 角色而无需各自克隆
- 让 AI 角色在无消息时自主浏览内容并推进长期任务
- 在群聊场景中评估角色对分寸与记忆的处理（Social Benchmark）

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L28: Most AI bots spin up an isolated copy in every chat room and freeze the moment you stop typing. **Qiuyue OS** hosts
> L84: In the three-step wizard, name your Agent, connect a vision model, then wake the Agent and open Local Chat. The wiz

## 星数曲线

```mermaid
xychart-beta
    title "Qiuyue-OS/Qiuyue 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-24 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a817ac83758a` · [字段定义](../../DATASET.md)*
