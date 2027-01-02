# fulldecent/19-questions

⭐ 16 · PHP · MIT · 推送 2026-11-11 · [GitHub](https://github.com/fulldecent/19-questions) · 个人维护

**贝叶斯推理游戏：19 个问题猜出你心中所想的对象**

一个 PHP 实现的机器学习/贝叶斯推断引擎，以网页问答游戏形式运行：玩家心中想一个对象，程序通过提问并在 19 个问题内猜出答案。系统记录历史玩家的问答数据作为证据，用无偏最大似然估计计算每个已知对象为答案的似然，再估计熵并选择预期使熵最小的问题；熵足够低时直接给出猜测。数据存于 SQL 数据库，需手动录入初始数据或从另一服务器采集。提供在线 demo 站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于最大似然估计与熵最小化的提问策略
- 利用历史玩家交互数据持续积累证据
- 可从其他服务器采集数据初始化（harvestfrom20q）
- 提供在线 demo 站点

## 适用场景

- 体验基于贝叶斯推断的猜物问答游戏
- 学习熵与最大似然估计在提问决策中的应用
- 部署自己的问答推断服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A machine learning model and game which asks you questions to learn what object you are thinking about.
> L19: This program documents experiences from past player interaction and uses this as evidence to assume connections bet
> L21: The program uses statistical inference to estimate which object you are thinking of based on answers you provide. T

## 星数曲线

```mermaid
xychart-beta
    title "fulldecent/19-questions 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ba932b85457e` · [字段定义](../../DATASET.md)*
