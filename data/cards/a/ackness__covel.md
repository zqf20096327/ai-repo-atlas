# ackness/covel

⭐ 84 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ackness/covel) · [官网](https://covel.cc/) · 个人维护 · 中文 README

**给玩家与创作者的智能体驱动 AI 角色扮演游戏框架与工作室**

Covel 是一个可游玩的 AI RPG 工作室和开源框架：NPC 关系、年鉴设定、任务、背包、剧情记忆、舞台调度等内容逐回合演化。核心机制为内核+插件包+世界包三层架构，插件通过版本化契约声明能力，世界包以 WorldData 协议打包设定。支持 OpenAI/Anthropic/DeepSeek/Qwen 模型槽位，自带骰子检定、任务日志、好感度等可选 RPG 机制插件。当前为早期访问版本（v0.0.55），API 与数据格式可能变更，跨版本升级需按文档备份数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内核/插件/世界包三层架构，插件通过版本化契约解耦
- 舞台模式提供视觉小说式界面（背景、立绘、打字机对话）
- WorldIR 事实投影让任务、背包、好感度等插件复用同一证据
- 内置 zh-CN/en-US/ru-RU 界面语言与世界包本地化机制

## 适用场景

- 用自建世界包进行 AI 驱动的交互式角色扮演
- 为 AI RPG 编写社区插件或可移植世界设定
- 在浏览器或桌面端以视觉小说/文本模式游玩 AI 故事

## 场景标签

 · 领域:游戏/AI 互动叙事

## 证据(README 行号)

> L16: Covel is both a playable AI RPG studio and an open-source framework where NPC relationships, almanac lore, quests, 
> L27: - ⚙️ **Composable plugin runtimes** — combine LLM agents, deterministic functions, UI panels, data schemas, events,
> L34: - 🔌 **Bring your own model** — OpenAI / Anthropic / DeepSeek / Qwen model slots. Local-first: SQLite on disk; Web m

## 星数曲线

```mermaid
xychart-beta
    title "ackness/covel 星数(近 18 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 59 --> 86
    line [63, 65, 66, 61, 70, 71, 72, 73, 74, 75, 76, 77, 78, 80, 81, 82, 83, 84]
```

2026-10-31 63 → 2026-12-03 84（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5d070963922b` · [字段定义](../../DATASET.md)*
