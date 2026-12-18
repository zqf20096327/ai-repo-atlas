# ackness/covel

⭐ 94 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ackness/covel) · [官网](https://covel.cc/) · 个人维护

**开源 AI 角色扮演游戏框架：插件化叙事与可携带世界包**

Covel 同时是一个可玩的 AI RPG 工作室和开源框架：内核负责调度、上下文组装、工具、持久化与渲染，玩法行为以插件形式组合（agent 运行时、确定性函数、UI 面板、事件与生命周期钩子），设定内容打包为可移植的世界包（lore、角色、规则、记忆块、场景等）。提供舞台模式（视觉小说式）与阅读模式，内置骰子检定、任务日志、物品袋、NPC 好感度等可选 RPG 机制。当前为 v0.0.59 早期访问，API、世界数据与插件清单可能随版本变化；提供 macOS/Windows 未签名桌面构建，源码与 Docker 方式需要 Node 26.13.1。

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

- 可组合插件运行时：LLM agent 与零 token 确定性函数在同一管线中协作
- 便携世界包通过统一 WorldData 导入协议捆绑设定、规则与媒体
- 舞台模式全屏视觉小说呈现与阅读模式可随时切换
- 模型槽支持 OpenAI/Anthropic/DeepSeek/Qwen，API key 自带

## 适用场景

- 在浏览器里玩由 AI 主持的互动故事跑团
- 为自创世界观制作可分享的世界包
- 开发社区插件扩展游戏机制或替换叙述者

## 场景标签

 · 领域:游戏/AI 互动叙事

## 证据(README 行号)

> L16: Covel is both a playable AI RPG studio and an open-source framework where NPC relationships, almanac lore, quests, 
> L30: - ⚙️ **Composable plugin runtimes** — combine LLM agents, deterministic functions, UI panels, data schemas, events,

## 星数曲线

```mermaid
xychart-beta
    title "ackness/covel 星数(近 18 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18"]
    y-axis "stars" 71 --> 96
    line [73, 74, 75, 76, 77, 78, 80, 81, 82, 83, 84, 85, 87, 90, 91, 93, 94, 94]
```

2026-11-19 73 → 2026-12-18 94（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b7a8529e9d73` · [字段定义](../../DATASET.md)*
