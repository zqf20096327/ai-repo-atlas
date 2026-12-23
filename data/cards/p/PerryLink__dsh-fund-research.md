# PerryLink/dsh-fund-research

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-fund-research) · [官网](https://www.npmjs.com/package/dsh-fund-research) · 个人维护 · 中文 README

**输入基金代码即生成可回溯中国公募基金研究报告的 DeepSeek Harness 插件**

面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点采集数据（免 key、礼貌间隔、12h 缓存），收益、回撤、Sharpe、持仓集中度与风格指标由纯函数确定性计算，封存前逐数字核查并生成带 SHA-256 清单与数字回溯表附录的版本化 Markdown 报告；上游失败或字段缺失时显式渲染「数据缺口」而非编造。提供 fund_research/fund_search/fund_compare/fund_portfolio 等 5 个工具，支持 offline 模式、断点续跑与后台任务。仅面向公开数据研究整理，不提供投资建议与交易功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全链路可回溯：snapshot.json 逐源 sha256 + 数字回溯表附录 + manifest 封存
- 指标计算全部由纯函数代码完成（README 声明 0 模型心算）
- 数据源失败或字段缺失时显式声明「数据缺口」，不编造数字
- fund_compare 支持共同截止日对齐的 2–8 只基金比较与组合加权分析

## 适用场景

- 输入六位基金代码生成一份指标可核查的研究报告
- 多只基金在同一截止日下做对齐比较与共同重仓分析
- 给定权重做基金组合净值与加权暴露分析
- 离线复用本地快照复现已有报告

## 场景标签

`金融量化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: `dsh-fund-research` 是面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点礼貌采集数据，全部收益、波动、最大回撤、Sharpe、持仓集中度与风格指标由纯函数确定性计算，封
> L64: - **全链路可回溯研究报告（`fund_research`）**：支持单基金 `code` 与多基金隔离 fan-out `codes`；产出概览、业绩拆解、持仓穿透、风格归因（简版）、经理画像、基准对比、风险与缺口声明、免责声
> L131: |**宿主版本**|DeepSeek Harness `>=0.3.0-rc.4 <0.4.0-0`（已于 `v0.3.0-rc.4` 验证；详见 docs/compatibility.md）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-fund-research 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-13", "2026-12-18", "2026-12-23"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-11-24 72 → 2026-12-23 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2f5ff34278bf` · [字段定义](../../DATASET.md)*
