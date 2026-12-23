# logicscooking/grok-hedge-fund

⭐ 5 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/logicscooking/grok-hedge-fund) · 个人维护

**用 Grok 驱动的个人 AI 对冲基金桌面：分析、辩论、风控、模拟交易**

以约 2,000 行 Python 实现的模拟基金交易台：数据台读取行情并打包指标，四个分析师、多空辩论、委员会主席与投资经理由 LLM 扮演，风控经理为纯代码硬规则（只能减仓），每笔决策输出 GO/GO SMALLER/NO-GO 及入场、止损、目标与仓位，写入纸面账本。三种运行模式：离线 --dry-run（模拟 agent，无需密钥）、--paste 借 Grok 网页版、xAI API 全自动（每标的 8 次调用）。默认纸面交易，无实盘券商代码；另含 14 种内置策略回测、66 条提示词与 26 张策略卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模式：离线 dry-run / Grok 网页 --paste / xAI API 全自动
- 风控经理为纯 Python 硬规则，只可减仓，经 2,000 条随机订单模糊测试
- 14 种内置策略回测，含成本计入与末 30% 留出集验证
- 支持 OPENAI_API_KEY/ANTHROPIC_API_KEY 与任意 OpenAI 兼容服务（--provider/GHF_BASE_URL）

## 适用场景

- 零成本离线跑通多 agent 交易决策流水线
- 一键回测均线交叉、RSI 回归等策略思路
- 把单条提示粘贴进 Grok 聊天即可模拟完整交易台

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Your own AI hedge fund run by Grok: an analyst team, a bull vs bear committee, a risk manager and a portfolio manag
> L29: about 2,000 lines of Python you can read in one sitting. Grok is the brain. The risk manager is plain code
> L118: |**Risk manager**|Plain Python|Hard rules: stop required and on the right side, max stop distance, max 1% equity r

## 星数曲线

```mermaid
xychart-beta
    title "logicscooking/grok-hedge-fund 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-17 5 → 2026-12-23 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `85bd5d13b9bf` · [字段定义](../../DATASET.md)*
