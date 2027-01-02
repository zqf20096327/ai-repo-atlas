# SonghaiFan/frankie-poker

⭐ 15 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/SonghaiFan/frankie-poker) · [官网](https://poker.songhai.site) · 个人维护 · 中文 README

**让大语言模型同桌打德州扑克的本地实验场**

基于 React 19/TypeScript/Vite 6 构建的无限注德州扑克网页应用：提供六个牌室共享虚拟资金，Local Practice 模式离线免 API key 用规则机器人练习；填入自己的 OpenRouter key 后可让 GPT、Claude、Gemini、DeepSeek、Grok、Kimi 等模型同桌对弈。支持按座位用实时牌局变量（成牌、听牌、牌面、胜率）编辑策略指令、逐街预览提示词，牌局日志记录 VPIP/PFR/AF 与行动解释，另提供无头 CLI 锦标赛脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个牌室共享虚拟资金，Local Practice 离线免 key 运行
- 通过 OpenRouter key 接入多个主流大模型作为对手
- 按座位编辑策略指令并逐街预览完整提示词
- 牌局日志记录各座位 VPIP/PFR/AF 与决策解释

## 适用场景

- 免登录离线练习无限注德州扑克
- 给不同模型配置不同策略并观察其出牌差异
- 本地运行无头 CLI 锦标赛对比模型表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: No-Limit Texas Hold'em against live language models or offline local bots, with one shared virtual bankroll across 
> L15: 无限注德州扑克实验场，可免密钥离线练习，也可接入真实大模型同桌对弈：
> L18: - **Live LLM opponents / 真实大模型同桌对弈**：Configure your own OpenRouter key in **AI connection** to seat GPT, Claude, Ge

## 星数曲线

```mermaid
xychart-beta
    title "SonghaiFan/frankie-poker 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8807d5083749` · [字段定义](../../DATASET.md)*
