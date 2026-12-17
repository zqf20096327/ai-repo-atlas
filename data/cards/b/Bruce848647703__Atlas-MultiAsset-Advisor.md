# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 212 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的多资产研究配置 DeepSeek Agent**

以 DeepSeek tool-calling 驱动的个人投资顾问 Agent：通过问卷与对话推断投资者适当性（C1–C5），在适当性硬约束下做 ETF 核心+A股股票卫星的多资产配置，支持回测、蒙特卡洛模拟、glide path、持仓分析与每日简报。量化核心为确定性实现，LLM 仅作为对话界面通过 27 个工具调用；工具参数校验、调用预算与提示注入清洗构成安全边界。提供 Streamlit 仪表盘与 FastAPI，Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C1–C5 适当性分层与优化器/报告双门槛约束
- 27 个工具的 tool-calling 循环，量化核心无 LLM 亦可运行
- 回测、蒙特卡洛、风险归因与 glide path 工具集
- 工具参数 schema 校验、调用预算与 prompt-injection 清洗

## 适用场景

- 按个人资金规模与风险等级生成多资产配置方案
- 对现有持仓做 X-Ray 分析与再平衡建议
- 用蒙特卡洛模拟估算目标达成概率

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L44: Key principle: **the quant core is fully deterministic** (plans work with no LLM —
> L46: interface**, driving the core through **27 tools**:

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 77 --> 245
    line [91, 104, 106, 115, 123, 133, 145, 164, 172, 184, 188, 201, 221, 231, 213, 213]
```

2026-11-18 91 → 2026-12-17 213（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `711171b981f7` · [字段定义](../../DATASET.md)*
