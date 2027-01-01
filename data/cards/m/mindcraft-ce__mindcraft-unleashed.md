# mindcraft-ce/mindcraft-unleashed

⭐ 16 · Kotlin · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mindcraft-ce/mindcraft-unleashed) · [官网](https://docs.mindcraft-ce.com/unleashed/) · 组织维护

**让 AI 玩家运行在真实 Minecraft 客户端内的 Fabric/NeoForge 模组**

原生 Kotlin 客户端模组，直接在 Minecraft Java 版（26.1.1–26.3）内运行 LLM 驱动的 bot，区别于通过协议重实现的机器人方案。采用 Brain/Task/RP 三代理架构，集成 Baritone 寻路、第一人称视觉（GPU/CPU）、语音对话与沙盒化 GraalJS 脚本。提供 headless 包与客户端 mod 两种运行方式，带浏览器 dashboard 与游戏内 HUD。处于公开测试阶段，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Brain/Task/RP 三代理架构与单循环模式
- 端到端物品获取（obtain）覆盖挖掘、冶炼、农业、猪灵以物易物等配方树
- 第一人称视觉：真实帧缓冲或 CPU 体素光线投射回退
- 支持 OpenAI 兼容 STT/TTS 端点的语音对话与噪声/幻觉过滤

## 适用场景

- 在自己的服务器上运行可自主挖矿、合成、生存的 AI 玩家
- 与 bot 并肩游玩并在第一人称观察其行为
- 无 GPU 的服务器上以 headless 方式运行 bot 并从浏览器控制
- 为模组机器编写知识包和可复用的 JavaScript 技能

## 场景标签

 · 领域:游戏/AI agent 应用

## 证据(README 行号)

> L24: **Mindcraft Unleashed** takes the other route: it is a **native Kotlin client mod for Fabric and NeoForge** that ru
> L33: - **Three-agent architecture (`Brain` / `Task` / `RP`)** — An event-driven **Brain** reads chat and world events, t
> L40: - **Bring any model — or coding agent** — Works with the free **Andy API** (including one-click OAuth sign-in in th

## 星数曲线

```mermaid
xychart-beta
    title "mindcraft-ce/mindcraft-unleashed 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 17
    line [3, 4, 5, 7, 8, 9, 10, 12, 13, 15, 16, 16]
```

2026-12-16 3 → 2027-01-01 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c32fa0f02784` · [字段定义](../../DATASET.md)*
