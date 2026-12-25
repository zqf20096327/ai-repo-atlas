# YYYJH1/auction-night

⭐ 51 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/YYYJH1/auction-night) · [官网](https://yyyjh1.github.io/auction-night/) · 个人维护 · 中文 README

**六个 LLM 与两个规则机器人在六种拍卖规则下竞拍的复放实验项目**

用 Python 编排的拍卖实验：六个语言模型座位和两个规则机器人为十二件拍品竞价，分别采用英式、荷兰式、一级/二级密封、全支付、盲盒六种教科书拍卖机制，并由主持人与两位裁判复盘。每晚对局以种子驱动保存为逐字节可复放的录像，发布为静态网页；排行榜与赛季数据随仓库发布。真实模型经阿里云百炼 API 调用，本地开放模型可经 vLLM/Ollama 免费运行，也支持无 key 的模拟对局和人类玩家占座。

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

- 六种教科书拍卖机制（英式、荷兰式、一级/二级密封、全支付、盲盒）
- 每晚对局保存为逐字节可复放录像并发布为静态网页
- 支持 vLLM/Ollama 本地模型、无 key 模拟对局与人类玩家占座
- 提供种子提交、串谋检测等透明度文档

## 适用场景

- 观看并猜测各模型在盲盒拍卖中的出价结果
- 本地用开放模型组织一晚免费拍卖对局
- 研究 LLM 在不同拍卖机制下的出价行为与串谋迹象

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Six language models and two rule-based bots bid for twelve lots under six textbook auction rules. Afterwards a host
> L18: - Six language models and two rule-based bots bid for twelve lots in one night.
> L21: - Every night is saved as a recording that replays byte for byte without a network, and it is published as a static

## 星数曲线

```mermaid
xychart-beta
    title "YYYJH1/auction-night 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-26 51 → 2026-12-25 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `27a13d3e06d0` · [字段定义](../../DATASET.md)*
