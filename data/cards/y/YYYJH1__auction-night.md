# YYYJH1/auction-night

⭐ 51 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/YYYJH1/auction-night) · [官网](https://yyyjh1.github.io/auction-night/) · 个人维护 · 中文 README

**六个 LLM 在六种拍卖规则下竞拍的回放实验**

以拍卖为舞台的多模型对抗演示：六个语言模型座位加两个规则机器人，在英式、荷兰式、一价/二价密封、全支付、盲盒六种机制下竞拍十二个标的，随后由主持人与两名评审复盘。每场记录为可逐字节离线回放的静态页面，含排行榜与赛季存档。支持无 key 的模拟场次、本地 vLLM/Ollama 模型场次（人可入座一个座位）与经阿里云百炼 API 的真实模型场次。MIT 许可，需 Python 3.12+ 与 uv。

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

- 六种教科书拍卖机制与真实模型混编出价
- 逐字节可复现的离线静态回放页与排行榜
- 本地开源模型经 vLLM/Ollama 免费跑全场，人类可占一个座位
- 种子提交与合谋检查等透明性文档

## 适用场景

- 观察不同 LLM 在拍卖机制下的出价行为
- 课堂演示拍卖理论与机制设计
- 本地跑一场零成本的模型拍卖夜

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Six language models and two rule-based bots bid for twelve lots under six textbook auction rules. Afterwards a host
> L18: - Six language models and two rule-based bots bid for twelve lots in one night.
> L69: A night with real models goes through the API of Alibaba Cloud Model Studio (Bailian). The night in the GIF cost ab

## 星数曲线

```mermaid
xychart-beta
    title "YYYJH1/auction-night 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-25 51 → 2026-12-24 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0308f99a1898` · [字段定义](../../DATASET.md)*
