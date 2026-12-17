# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 213 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的多资产研究配置 AI 顾问**

以 DeepSeek 为工具调用模型的多资产投研 agent，覆盖股票/基金/债券/黄金/加密货币/期货。核心流程：问卷+对话推断判定投资者适当性等级（C1–C5）与资金分层，在硬约束下做 ETF 核心+个股卫星配置，支持回测、蒙特卡洛模拟、目标滑行路径、每日简报与图表生成。量化核心完全确定性、不依赖 LLM 即可运行，LLM 作为对话接口通过 27 个工具驱动核心，并提供工具参数校验、调用预算与提示注入清洗等安全边界。界面为 Streamlit，另带 FastAPI 服务。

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

- 问卷+对话推断的 C1–C5 适当性分级与资金分层双重约束
- 27 个 LLM 工具驱动的确定性量化核心（配置/回测/蒙特卡洛/归因/滑行路径）
- LLM 安全边界：参数 JSON schema 校验、工具调用预算、提示注入清洗
- 可选集成 Kairos 量化套件与 factor-forge 因子流水线

## 适用场景

- 为不同资金规模与风险等级的客户生成合规的多资产配置方案
- 对投资组合做持仓透视、风险归因与再平衡建议
- 用蒙特卡洛模拟评估财务目标的达成概率
- 将券商研报因子简报导入因子库并做截面打分验证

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `fda16715f321` · [字段定义](../../DATASET.md)*
