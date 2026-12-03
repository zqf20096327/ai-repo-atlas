# SilvioBaratto/optimizer

⭐ 177 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/SilvioBaratto/optimizer) · 个人维护

**给量化研究者用的组合优化工具集，含 LLM 桥接与模拟交易**

一个 uv 工作区形式的四包组合优化平台：纯 Python 的 skfolio/sklearn 优化库（26 个子模块、15 种优化器构建器、风险/衍生品/信用等 8 个研究工具）、定时刷新 PostgreSQL 的行情摄取守护进程（yfinance/FRED）、共享数据库层，以及 deepagents/langgraph 的 fund 桥接——优化器计算候选组合，LLM agent 准备并描述，用户自行选择，仅记录模拟单。库本身零 Docker/DB 依赖，守护进程与桥接需 PostgreSQL 16。声明为研究软件、非投资建议、不接券商执行。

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

- 15 种优化器构建器（Mean-Risk/HRP/HERC/NCO/CVaR 等）与 26 个子模块
- fund 桥接：优化器算候选组合，LLM agent 描述，用户人工选择，仅模拟单
- 纯库路径零 Docker/DB 依赖，pip 直接安装
- 密钥 Fernet+scrypt 加密存储，Yahoo 条款须确认后守护进程才启动

## 适用场景

- 在自己的代码里构建和调优组合优化流水线
- 定时保持 PostgreSQL 中的行情/基本面/宏观数据新鲜
- 让 LLM agent 准备候选组合并人工选择，记录模拟订单

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: > Portfolio optimization in one **uv workspace**: a composable skfolio /
> L52: |Have the optimizer compute candidate portfolios that LLM agents prepare and describe, then choose one yourself (pa
> L56: persist data. If all you want is optimization, install `portopt-core` and skip

## 星数曲线

```mermaid
xychart-beta
    title "SilvioBaratto/optimizer 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 175 --> 178
    line [177, 176, 177, 177]
```

2026-10-31 177 → 2026-12-03 177（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `20ed1605a70b` · [字段定义](../../DATASET.md)*
