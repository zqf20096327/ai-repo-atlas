# m3n4ce-dev/meme_traderv1

⭐ 4 · Python · GPL-3.0 · 推送 2026-11-22 · [GitHub](https://github.com/m3n4ce-dev/meme_traderv1) · 个人维护

**Solana memecoin 纸面交易机器人：先筛选 rug 再交易并自我评估**

面向 Solana pump.fun 的纸面交易机器人（默认 paper 模式），两部分组成：pump.fun 引擎监控每个新代币、按规则筛除 rug 与内部人发行，交易毕业前动量策略并支持跟单与 Telegram/X 信号；DexScreener 动量机器人经 RugCheck 检查后经 Jupiter 交易。内置四个运行在 Claude 或本地模型的 AI persona 对入场投票并逐票打分、edge check 判断结果是真实优势还是运气、回测与 exit lab 在录制数据上测试策略。README 明确记录 2026-10-11 起暂停：纸面测试未发现扣除成本后的交易优势。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rug 筛选规则：创作者自买/串行部署者/内部人聚集等多重检查
- 四个 AI persona 对入场投票并逐票按后续走势打分
- edge check 量化各策略 90% 区间与剔除最佳 3 笔后的结果
- 1,179 个测试通过，带 hash-chained 调用记录账本

## 适用场景

- 在不动真钱的情况下测试 memecoin 策略是否有真实优势
- 筛选 pump.fun 新代币的 rug 与内部人发行
- 让 AI persona 参与入场决策并回看其历史胜率
- 在录制数据上做回测与 walk-forward 验证

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: - **pump.fun engine** (the main one). It watches every new pump.fun token as it launches and screens out rugs and in
> L90: - **Lets AI personas vote.** Four personas (veteran, skeptic, narrative, quant) can review every entry the rules pi
> L16: > **Status: paused (2026-10-11).** Nine days of paper testing and measurement (2026-10-02 to 10-11) found no tradin

## 星数曲线

```mermaid
xychart-beta
    title "m3n4ce-dev/meme_traderv1 星数(近 3 点)"
    x-axis ["2026-11-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-15 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `16f4db57b708` · [字段定义](../../DATASET.md)*
