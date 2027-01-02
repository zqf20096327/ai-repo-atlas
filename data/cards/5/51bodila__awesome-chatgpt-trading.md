# 51bodila/awesome-chatgpt-trading

⭐ 1,260 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/51bodila/awesome-chatgpt-trading) · 个人维护

**量化交易学习课程与 AI 交易 agent 工具集**

以课程+工具包形式组织的仓库：路径 A 提供量化交易学习地图、30 天计划、44 个策略、13 个可运行回测与 100 个 ChatGPT 提示词，以 ChatGPT/Codex 作为导师；路径 B 提供交易台，基于 Vibe-Trading、TradingAgents、ai-hedge-fund 三个开源仓库组成多 agent 流程，输出 GO/GO SMALLER/NO-GO 与入场、止损、仓位建议，默认仅模拟盘，实盘需手动开启，运行需 OPENAI_API_KEY 或 codex login。声明为非官方社区项目，内容仅供教育非投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 路径 A：7 阶段学习地图、30 天计划、44 个策略、13 个可运行 Python 回测
- 路径 B：多 agent 交易台（多空委员会+裁判），输出带入场/止损/目标的交易决策
- 默认 paper trading，实盘默认关闭并需经 LIVE.md 门控开启
- Codex 内置 learn/explain/backtest/quiz/critique/desk 六个技能

## 适用场景

- 从零学习量化交易并以 ChatGPT/Codex 作为导师
- 用 AI agent 团队在 Alpaca 上跑模拟盘交易流程
- 对策略想法做回测与风险规则约束的判研

## 场景标签

`金融量化` `教程课程` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L34: |**B**|**Trade now with trading agents**|The desk: GPT-6.3 Astra as the brain on top of three proven open-source tr
> L52: GPT-6.3 Astra writes the trade idea, Vibe-Trading backtests it, a committee argues bull against bear, and an Astra 

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/awesome-chatgpt-trading 星数(近 19 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 859 --> 1295
    line [895, 1002, 1095, 1134, 1158, 1178, 1191, 1205, 1221, 1225, 1226, 1233, 1240, 1246, 1251, 1254, 1256, 1259, 1259]
```

2026-12-14 895 → 2027-01-02 1,259（+364）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `b1bd86fd01e4` · [字段定义](../../DATASET.md)*
