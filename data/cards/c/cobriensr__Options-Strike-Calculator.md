# cobriensr/Options-Strike-Calculator

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/cobriensr/Options-Strike-Calculator) · [官网](https://theta-options.com/) · 个人维护

**面向 0DTE SPX 期权交易者的分析与 AI 图表解读平台**

单所有者使用的 0DTE SPX 期权分析平台：提供 Black-Scholes 定价、delta 目标行权价表、iron condor/BWB 盈亏与 PoP 计算、dealer gamma/敞口仪表盘、盘中异动期权提醒与持仓跟踪；接入 Schwab、Unusual Whales、GEXBot 实时行情，并含 AI 图表解读端点（Claude）与 Python ML 研究管线。前端 React 19 + TypeScript 部署于 Vercel，Python 服务运行于 Railway，数据层为 Neon Postgres 与 Upstash Redis，附 2.5 万+ Vitest 测试。支持访客只读访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- delta 目标行权价表与 iron condor/BWB 盈亏计算（基于 9,102 天历史 VIX-SPX 数据）
- dealer gamma/敞口、资金流与 0DTE 希腊字母热图仪表盘
- Claude Opus 4.7 图表解读端点，注入每周自改进 lessons 管线
- 梯度提升模型产出 Take-It 概率，sidecar 提供 SHAP 标记

## 适用场景

- 为当日到期的 SPX 期权交易计算行权价与组合盈亏
- 查看 dealer gamma 定位与盘中异动期权流
- 上传 Periscope 截图获取 AI 结构/入场/对冲建议

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Production-grade 0DTE SPX options analysis platform: Black-Scholes pricing, AI-powered chart analysis (Claude Opus 4
> L37: - **AI** — Anthropic Claude Opus 4.7 (chart analysis, weekly lesson curation) with Sonnet 4.6 as its fallback and f

## 星数曲线

```mermaid
xychart-beta
    title "cobriensr/Options-Strike-Calculator 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-12-02 22 → 2027-01-01 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3acba46dfc35` · [字段定义](../../DATASET.md)*
