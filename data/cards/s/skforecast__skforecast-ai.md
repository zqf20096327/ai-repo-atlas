# skforecast/skforecast-ai

⭐ 52 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/skforecast/skforecast-ai) · [官网](https://ai.skforecast.org) · 组织维护 · 中文 README

**时序预测助手：确定性建模决策+可复现脚本，LLM 仅解释**

基于 skforecast 的 Python 时序预测助手：输入时间序列后自动做数据画像、按确定性规则选择模型与滞后特征、执行回测验证并返回预测结果及生成该结果的独立 skforecast 脚本；相同输入始终产生相同输出。可选 LLM 层通过 ask() 解释决策、按提示细化计划或生成交叉验证策略，LLM 输出经 Pydantic 校验，不改变预测结果，且默认不发送数据行。同时提供 CLI 与面向 Claude Code、Cursor 等编码代理的 MCP 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性规则引擎：每项决策对应可读规则，同输入同输出
- forecast() 返回的预测与 forecast_code() 返回的脚本一致，脚本可脱离本工具用 skforecast 运行
- 可选 LLM 层：ask()/refine_plan()/create_cv()，输出经 Pydantic 校验
- MCP 服务器将同一管线作为工具提供给编码代理

## 适用场景

- 为业务时间序列快速生成带预测区间的预测与回测
- 对比多个模型配置并输出带季节朴素基线的排名
- 让编码代理通过自然语言调用预测管线
- 生成可审计、可独立复跑的 skforecast 脚本

## 场景标签

 · 领域:机器学习/时序预测

## 证据(README 行号)

> L13: **The forecasting assistant that shows its work.** Give skforecast-ai a time series: it profiles the data, chooses 
> L100: The engine chooses among the forecasters of skforecast: recursive and direct, multi-series and multivariate, stati

## 星数曲线

```mermaid
xychart-beta
    title "skforecast/skforecast-ai 星数(近 2 点)"
    x-axis ["2026-10-30", "2026-12-02"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-10-30 52 → 2026-12-02 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5029b86deac9` · [字段定义](../../DATASET.md)*
