# ackness/covel

⭐ 94 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ackness/covel) · [官网](https://covel.cc/) · 组织维护 · 中文 README

**AI RPG 框架与可玩工作室：插件化驱动互动故事与世界观**

Covel 同时是可玩的 AI RPG 工作室与开源框架：内核负责调度、上下文组装、工具、校验与持久化，RPG 机制（骰子检定、任务日志、背包、NPC 好感度）以可选插件形式提供，设定以可携带的世界包（world.yaml/WORLD.md/WorldData 导入协议）分发。提供舞台模式（视觉小说式）与阅读模式两种游玩方式，界面内置 zh-CN/en-US/ru-RU 语言目录，四个内置世界提供中英文版本。当前为 Early access（v0.0.57），API、世界数据与插件清单可能在版本间变动；升级需自行备份数据库且不迁移旧存档。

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

- 可组合插件运行时：LLM agent、确定性函数、UI 面板、事件与生命周期钩子经能力契约管线组合
- 可携带世界包：单一 WorldData 导入协议捆绑设定、角色、规则、记忆块与媒体
- 共享 WorldIR 事实投影供任务、背包、好感度等插件复用同一证据
- 内置 zh-CN/en-US/ru-RU 界面目录，世界包支持逐文件多语言版本与回退

## 适用场景

- 用 AI 驱动的视觉小说/文字冒险方式跑团游玩
- 以插件扩展或替换叙事、规则、图像生成等玩法机制
- 制作并分发带多语言版本的可携带 AI 互动故事世界包

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: Covel is both a playable AI RPG studio and an open-source framework where NPC relationships, almanac lore, quests, 
> L27: - ⚙️ **Composable plugin runtimes** — combine LLM agents, deterministic functions, UI panels, data schemas, events,
> L34: - 🔌 **Bring your own model** — OpenAI / Anthropic / DeepSeek / Qwen model slots. Local-first: SQLite on disk; Web m

## 星数曲线

```mermaid
xychart-beta
    title "ackness/covel 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 70 --> 96
    line [72, 73, 74, 75, 76, 77, 78, 80, 81, 82, 83, 84, 85, 87, 90, 91, 93, 94, 94]
```

2026-11-18 72 → 2026-12-17 94（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `591aa935ab4e` · [字段定义](../../DATASET.md)*
