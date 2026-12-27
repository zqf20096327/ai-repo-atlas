# NoblerWorks-HQ/WarGames

⭐ 23 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/NoblerWorks-HQ/WarGames) · [官网](https://wargames.noblerworks.com/) · 组织维护

**三大国由 LLM 指挥的地缘战略对战模拟游戏**

基于 TypeScript/Vite/Express/Leaflet 的 AI 地缘战略模拟：NATO、俄罗斯、中国三方在同一地图上竞争，每个阵营由一个 LLM 每回合下达最多 3 条指令（移动、攻击、外交、核打击等），游戏引擎严格校验指令并结算，另有旁白 AI 生成新闻播报。提供 Web 界面（暂停/步进/战况室/回放/Elo 排行榜）、HTTP API、回合存档、成本统计与锦标赛模式（轮换座位、共享骰子种子、预算上限）。运行需配置至少一个 AI 提供商的 API key，每局消耗额度。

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

- 三方阵营可混合配置不同 LLM 提供商（含免 API key 的 Claude Code 通道）
- 锦标赛模式：座位轮换消去位置优势，输出胜率/得分/成本对比
- 每回合存档、可回放，并生成自包含 HTML 复盘页
- 支持任意 OpenAI 兼容端点接入本地模型

## 适用场景

- 在浏览器里观看多个 LLM 阵营的对战回放
- 用锦标赛模式对比不同模型在固定规则下的表现
- 配置本地模型端点免付费运行模拟

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L16: AI-powered geopolitical strategy simulation. Three great powers - NATO, Russia, and China - compete for territory, 
> L76: War Games supports three AI providers. Pick whichever you prefer - you only need one.
> L158: 2. All three AI factions receive their briefing and respond with up to 3 orders (move, attack, fortify, recruit, t

## 星数曲线

```mermaid
xychart-beta
    title "NoblerWorks-HQ/WarGames 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-10", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 24
    line [17, 18, 20, 21, 22, 23, 23]
```

2026-11-28 17 → 2026-12-27 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `de51493d24b1` · [字段定义](../../DATASET.md)*
