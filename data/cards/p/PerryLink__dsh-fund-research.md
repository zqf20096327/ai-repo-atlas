# PerryLink/dsh-fund-research

⭐ 74 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PerryLink/dsh-fund-research) · [官网](https://www.npmjs.com/package/dsh-fund-research) · 个人维护 · 中文 README

**给 DeepSeek Harness 用的中国公募基金确定性研究报告插件**

面向 DeepSeek Harness 的社区插件：输入六位基金代码，从天天基金与东方财富公开端点礼貌采集数据，收益、波动、回撤、Sharpe、持仓集中度与风格指标由纯函数代码确定性计算（不依赖模型心算），封存带 SHA-256 清单与数字回溯表附录的版本化 Markdown 报告；上游数据缺失时渲染显式数据缺口而非编造。要求宿主 DSH 特定版本与 Node 24/26，仅做研究整理，不提供投资建议或交易功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指标全部由纯函数代码计算，封存前逐数字核查（snapshot.json + sha256 清单）
- 五个带 fund_ 前缀的工具：单基金研究、快照、检索、2–8 只基金对齐比较、加权组合分析
- 支持 offline 模式、断点续跑、asOfDate 截点与后台 job
- 免 key 免登录采集公开端点，默认 1000ms 礼貌间隔 + 12h 缓存

## 适用场景

- 输入基金代码生成可回溯的封存研究报告
- 多只基金按共同截止日对齐比较持仓
- 给定权重计算基金组合净值与前十大暴露

## 场景标签

`工作流自动化` `金融量化` · 领域:效率与自动化

## 证据(README 行号)

> L10: *Chinese public mutual fund research plugin for DeepSeek Harness: fund search, deterministic metrics, sealed Markdo
> L31: `dsh-fund-research` 是面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点礼貌采集数据，全部收益、波动、最大回撤、Sharpe、持仓集中度与风格指标由纯函数确定性计算，封
> L65: |**模型与上下文**|指标计算、图表生成与数字回溯均为确定性代码（0 模型心算）；`promptSection` 默认关闭|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-fund-research 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-18", "2026-12-28", "2026-12-31"]
    y-axis "stars" 71 --> 75
    line [73, 72, 73, 74, 74]
```

2026-12-01 73 → 2026-12-31 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f160088a6cfb` · [字段定义](../../DATASET.md)*
