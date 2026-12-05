# Bruce848647703/Atlas-MultiAsset-Advisor

⭐ 184 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Bruce848647703/Atlas-MultiAsset-Advisor) · 个人维护 · 中文 README

**面向个人投资者的 DeepSeek 多资产投资顾问 agent**

以 DeepSeek tool-calling 驱动的多资产投资顾问 agent，覆盖股票/基金、债券、黄金、加密货币与期货。量化核心完全确定性（无 LLM 也可运行），LLM 仅作为对话接口，通过 27 个工具调用核心；按投资者适当性分层（C1–C5）与资金规模分层双重约束输出配置方案，并集成宏观/地缘情报、因子库自进化、家族办公室全球布局与 Streamlit 仪表盘。声明为研究/工程材料，输出不构成持牌投资建议。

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

- 确定性量化核心 + LLM 作为对话接口，27 个工具调用
- C1–C5 适当性分层与资金规模双重门槛校验
- 因子自进化（KB 导入、实证 IC 学习）与 Factor Forge 集成
- 工具流量按不可信输入处理：参数校验、预算上限与提示注入防护

## 适用场景

- 为个人投资组合生成多资产配置方案
- 按适当性等级筛选匹配的投资策略
- 构建并验证自定义因子并做横截面打分
- 家族办公室场景下的全球资产布局评估

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: > A DeepSeek tool-calling agent for personal investing across **equities/funds,
> L41: Key principle: **the quant core is fully deterministic** (plans work with no LLM —
> L43: interface**, driving the core through **27 tools**:

## 星数曲线

```mermaid
xychart-beta
    title "Bruce848647703/Atlas-MultiAsset-Advisor 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 27 --> 198
    line [41, 69, 81, 91, 104, 106, 115, 123, 133, 145, 164, 172, 184]
```

2026-11-08 41 → 2026-12-05 184（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2083acad006f` · [字段定义](../../DATASET.md)*
