# ackness/covel

⭐ 87 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/ackness/covel) · [官网](https://covel.cc/) · 个人维护 · 中文 README

**开源 agentic AI 角色扮演框架：插件化 AI RPG 工作室**

Covel 是可玩的 AI RPG 工作室与开源框架：NPC 关系、年鉴传说、任务、背包、故事记忆与舞台演出随回合演进。架构分 Kernel（调度/上下文组装/工具/持久化）、插件包（agent/函数运行时、UI、契约）与世界包（world.yaml+WORLD.md+WorldData 导入协议）三层，插件通过版本化契约解析、不依赖具体插件 ID。提供舞台模式（视觉小说式）与阅读模式两种玩法，内置 zh-CN/en-US/ru-RU UI 目录与世界多语言版本。当前为 early access（v0.0.57），API 与数据格式可能变动，升级需手动备份且不迁移旧存档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可组合插件运行时：LLM agent、确定性函数、UI、契约、事件与生命周期钩子在能力驱动管线中组合
- 便携世界包经 WorldData 导入协议打包传说、角色、规则、记忆与媒体
- 舞台模式全屏视觉小说与阅读模式文本玩法可随时切换
- OpenAI/Anthropic/DeepSeek/Qwen 模型槽位；Web 模式 API key 存 localStorage，桌面模式存 ~/.covel/keys.env

## 适用场景

- 在浏览器或桌面端游玩 AI 驱动的互动故事与 RPG
- 以世界包形式创作并分发自带规则与传说的设定
- 用 PLUGIN.md/RUNTIME.md 编写可替换的社区插件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: Covel is both a playable AI RPG studio and an open-source framework where NPC relationships, almanac lore, quests, 
> L27: - ⚙️ **Composable plugin runtimes** — combine LLM agents, deterministic functions, UI panels, data schemas, events,
> L34: - 🔌 **Bring your own model** — OpenAI / Anthropic / DeepSeek / Qwen model slots. Local-first: SQLite on disk; Web m

## 星数曲线

```mermaid
xychart-beta
    title "ackness/covel 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 59 --> 89
    line [61, 70, 71, 72, 73, 74, 75, 76, 77, 78, 80, 81, 82, 83, 84, 85, 87]
```

2026-11-07 61 → 2026-12-07 87（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `84e869029d00` · [字段定义](../../DATASET.md)*
