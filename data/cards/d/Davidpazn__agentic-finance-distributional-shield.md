# Davidpazn/agentic-finance-distributional-shield

⭐ 21 · Jupyter Notebook · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Davidpazn/agentic-finance-distributional-shield) · [官网](https://www.wiley.com/en-gb/agentic-finance-mathematics-architecture-and-governance-for-ai-agents-in-finance-p-9781394380879) · 组织维护

**《Agentic Finance》配套代码：AI 交易代理的分布式风险屏蔽层**

Wiley 图书《Agentic Finance》的官方配套仓库：140 个可运行示例、16 章笔记本，以及 pip 可安装的 `agentic_spine` 风险屏蔽库（类型化 Pydantic 合约、政策限额、蒙特卡洛 VaR/CVaR、尾部概率、审计日志回放）。代理提议的交易须通过机构屏蔽与分布式屏蔽两级确定性检查才输出 execute/escalate/reject。全部离线运行，使用合成数据与 mock 模型、固定种子，每次决策一致；需 Python 3.9+，库仅依赖 numpy 与 Pydantic。定位为教学代码而非交易系统，另提供五项 Agent Skills 与四个 Claude Code hooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agentic_spine 库：typed contracts + Monte Carlo VaR/CVaR 风险判定，pip 安装，仅依赖 numpy 与 Pydantic
- fail-closed 流水线：格式错误输入即停，决策写入可回放的审计日志
- 合成数据、mock 模型、固定种子，完全离线且结果可复现，无需 API key
- 140 个示例、16 章笔记本与可复现图书主表实验（make reproduce）

## 适用场景

- 对照图书逐章学习 agentic finance 的代码实现
- 在自己的 AI 交易代理中接入交易风险屏蔽与审计日志
- 复现并检验图书的执行主表实验结果

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L29: |**The risk shield**|`agentic_spine`, a library you install with pip: typed contracts, policy limits, Monte Carlo V
> L32: |**Skills and hooks**|The same rule inside an agent harness: five Agent Skills and four Claude Code hooks|
> L21: Everything runs offline and gives the same decisions every time: synthetic market data, mocked language models, fix

## 星数曲线

```mermaid
xychart-beta
    title "Davidpazn/agentic-finance-distributional-shield 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 22
    line [10, 13, 14, 16, 17, 19, 20, 21, 21]
```

2026-12-06 10 → 2026-12-19 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a7dc6eda8d96` · [字段定义](../../DATASET.md)*
