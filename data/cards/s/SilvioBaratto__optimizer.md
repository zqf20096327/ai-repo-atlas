# SilvioBaratto/optimizer

⭐ 177 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/SilvioBaratto/optimizer) · 个人维护

**基于 skfolio 的投资组合优化工具集与 LLM 桥接的纸面交易工作台**

一个 uv workspace 形式的四个 Python 包：纯 Python 的 skfolio/scikit-learn 组合优化库（26 个子模块、15 个优化器构建器、VaR/回测/衍生品定价等研究工具）、定时行情摄取守护进程（PostgreSQL）、共享数据库层，以及 `fund` 桥接——优化器计算候选组合、LLM agent 准备与描述、用户自行选择，仅生成纸面订单，不向券商下单。声明为研究软件，非投资建议；源码以 PolyForm Noncommercial 1.0.0 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 优化库零 Docker/DB 依赖可独立安装使用
- fund 桥接：LLM agent 准备与描述候选组合，用户选择，仅纸面订单
- 15 个优化器构建器与 8 个研究工具（VaR、Black-Scholes、Merton、Kelly 等）
- cockpit 终端应用提供十个视图、价格图与数据表浏览

## 适用场景

- 在自己的代码中构建和调优组合优化流水线
- 定时维护本地 PostgreSQL 的行情/基本面/宏观数据
- 让 LLM agent 辅助生成候选组合并做纸面交易演练

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L6: > **bridge** (`fund`) where the optimizer computes candidate portfolios, you choose,
> L52: |Have the optimizer compute candidate portfolios that LLM agents prepare and describe, then choose one yourself (pa
> L95: |`packages/portopt-core/` (declared from the repo-root `pyproject.toml`)|`portopt-core`|`optimizer`|Pure-Python opt

## 星数曲线

```mermaid
xychart-beta
    title "SilvioBaratto/optimizer 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 176 --> 178
    line [177, 177]
```

2026-11-26 177 → 2026-12-25 177（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `82c6ea23b285` · [字段定义](../../DATASET.md)*
