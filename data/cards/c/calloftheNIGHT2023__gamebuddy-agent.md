# calloftheNIGHT2023/gamebuddy-agent

⭐ 36 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/calloftheNIGHT2023/gamebuddy-agent) · [官网](http://www.gamebuddyagent.site/) · 个人维护 · 中文 README

**浏览器中的游戏分析与复盘工具，为玩家提供局势解读与建议**

基于 FastAPI 后端与 Next.js 前端的浏览器游戏分析项目：将游戏状态（或截图占位输入）规范化后运行游戏包分析逻辑，输出局势总结、阶段判断、战术建议与复盘式失误分析；设置 OpenRouter key 后可用 LLM 增强启发式分析并支持兼容 OpenAI 的 function calling（带工具白名单与调用约束），无 key 时回退到内置规则路径。附带三个浏览器可玩回合制小游戏与玩家记忆模块；数据默认写入本地 SQLite，可选 MongoDB 复制，无 API key 与 MongoDB 即可运行。明确不支持作弊、自动化脚本与反作弊绕过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 API key 与 MongoDB 即可本地运行，LLM 为可选增强
- OpenAI 兼容 function calling：本地工具白名单、严格参数与调用次数约束，超时回退保留本地结果
- 三个浏览器可玩回合制游戏，分析绑定场景与回合快照
- 中英文双语界面与结构化复盘报告输出

## 适用场景

- 对局后复盘，查看失误分析与后续行动建议
- 局面解读与轻量教学指导
- 在同一项目中验证模块化分析流程与浏览器原型

## 场景标签

 · 领域:游戏/分析工具

## 证据(README 行号)

> L51: GameBuddy Agent is a browser-based game analysis lab. It combines structured review demos with playable sandbox mod
> L67: GameBuddy Agent is a strategy and review tool with a playable frontend surface.
> L158: If `OPENROUTER_API_KEY` is set, the backend can enhance heuristic analysis with an LLM response. If it is not set,

## 星数曲线

```mermaid
xychart-beta
    title "calloftheNIGHT2023/gamebuddy-agent 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-10 36 → 2026-12-09 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c490b2fef55a` · [字段定义](../../DATASET.md)*
