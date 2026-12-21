# Mattbusel/FinRL_DeepSeek_Crypto_Trading

⭐ 19 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/Mattbusel/FinRL_DeepSeek_Crypto_Trading) · 个人维护

**用 DeepSeek 新闻打分训练 DQN 智能体交易比特币的研究代码**

基于 FinRL Contest 2024 Task 1 起始套件的研究项目：在 1 秒级 BTC 数据上训练 3 个 DQN 智能体，用 DeepSeek V3 对新闻标题打分，投票输出卖出/持有/买入信号，并在 FinRL 比赛模拟器中回放。README 报告 68 个测试小时的回测结果。定位为研究代码，声明不构成投资建议；无需 API key，笔记本电脑 CPU 约 15 秒可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1 秒级 BTC 数据上训练 3 个 DQN 智能体
- DeepSeek V3 对新闻标题打分并投票决策（卖/持/买）
- FinRL 比赛模拟器回放
- 无需 API key，笔记本 CPU 约 15 秒运行

## 适用场景

- 复现 LLM 新闻情绪 + 强化学习交易策略的回测实验
- 在 FinRL 比赛模拟器框架下研究 BTC 交易智能体
- 学习 DQN 与新闻打分结合的交易代码实现

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L5: AI agents that trade Bitcoin and read the news.
> L10: - Scores headlines with DeepSeek V3

## 星数曲线

```mermaid
xychart-beta
    title "Mattbusel/FinRL_DeepSeek_Crypto_Trading 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bf2fdb30d7aa` · [字段定义](../../DATASET.md)*
