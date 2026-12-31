# qrak/LLM_trader

⭐ 145 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/qrak/LLM_trader) · [官网](https://semanticsignal.qrak.org) · 个人维护 · 中文 README

**公开实盘模拟账本的 LLM 加密货币交易 agent**

名为 Semantic Signal 的实验性交易 agent：每根 K 线收盘后将市场指标、新闻与已平仓交易记忆发送给文本模型，再用确定性风控规则校验模型输出；图表仅用于仪表盘与 Discord 展示，不作为模型输入。默认 paper trading（模拟盘），公共账本冻结在 results 快照中并附复现脚本；下单转发需单独的执行器。README 自述为实验软件、非投资建议，模拟结果不构成盈利证明。要求 Python 3.13，约 3 GB 磁盘，单个 API key 或本地 OpenAI/Anthropic 兼容服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每周期输出图表、提示词、检索到的记忆与亏损记录的公开账本
- 确定性风控规则校验模型答案，图表不作为模型输入
- 冻结快照的可复现基准脚本（results_report / replay_bench）
- 可选 order forwarding 需独立执行器

## 适用场景

- 用模拟盘验证 LLM 交易策略而不投真钱
- 复现并审计作者公开的 78 天交易结果
- 对比模型退出与多种机械退出规则的回放基准

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L13: **Semantic Signal** is an experimental trading agent. On each closed candle it sends market indicators, news and cl
> L73: Python **3.13** only, ~3 GB of disk, one API key (or any local OpenAI- or Anthropic-compatible server). Platform la

## 星数曲线

```mermaid
xychart-beta
    title "qrak/LLM_trader 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-30", "2026-12-31"]
    y-axis "stars" 140 --> 146
    line [141, 143, 145, 145]
```

2026-12-02 141 → 2026-12-31 145（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e95dba113219` · [字段定义](../../DATASET.md)*
