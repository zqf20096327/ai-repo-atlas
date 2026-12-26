# toki-plus/ai-trader-for-mt4

⭐ 31 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/toki-plus/ai-trader-for-mt4) · 个人维护 · 中文 README

**面向 MT4 交易者的 AI 分析与受控执行研究原型**

Python 编写的 MetaTrader 4 交易研究原型，把行情读取、LLM 分析、风险校验和订单执行串成一条流程。AI 按 ReAct 模式循环执行 Prepare-Scan-Act-Conclude 工作流，调用 30 余个原子工具与四大高级工作流；通过文件桥接 EA 与 MT4 通信，SQLite 维护订单状态，PyQt5 桌面界面展示思考日志与持仓。仅提供 Windows 运行包与源码，要求 MT4 终端与至少一个 LLM API Key，README 明确建议仅在模拟账户使用。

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

- ReAct 工作流 + 确定性风险规则校验执行边界
- 基于文件读写的 MT4–Python 异步桥接（生产者–消费者模式）
- 30 余个原子工具与四大高级工作流封装
- PyQt5 界面完整展示思考、工具调用与订单日志

## 适用场景

- 在 MT4 模拟账户上观察 AI 分析与交易执行的完整链路
- 研究如何把大模型输出约束为可审计的交易动作
- 复盘 AI 每一步思考、工具调用与终端反馈

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L5: 在同一界面查看 MT4 的连接、交易规则、持仓和 AI 分析日志。这套原型把行情读取、模型分析、风险校验和结果记录串在一起，适合研究 AI 怎样和现有交易终端协作。
> L66: - AI 遵循类 ReAct（Reason + Act）模式，按 **`Prepare -> Scan -> Act -> Conclude`** 的标准流程循环，每一步都基于工具返回的结构化报告而非凭空推断。
> L113: - 至少一个受支持的 LLM API Key（OpenAI / DeepSeek / Moonshot）；Jina API Key 可选，用于新闻检索

## 星数曲线

```mermaid
xychart-beta
    title "toki-plus/ai-trader-for-mt4 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-26"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-27 30 → 2026-12-26 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0d82d9ca8f09` · [字段定义](../../DATASET.md)*
