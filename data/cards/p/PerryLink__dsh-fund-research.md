# PerryLink/dsh-fund-research

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-fund-research) · [官网](https://www.npmjs.com/package/dsh-fund-research) · 个人维护 · 中文 README

**DeepSeek Harness 基金研究插件：代码生成可回溯基金报告**

面向 DeepSeek Harness 的中国公募基金研究插件：输入六位基金代码，从天天基金与东方财富公开端点采集数据，收益、回撤、Sharpe、持仓集中度等指标由纯函数确定性计算（非模型生成），封存带 SHA-256 清单与数字回溯表附录的版本化 Markdown 报告。支持多基金对齐比较、加权组合分析、断点续跑与离线复用快照；上游数据缺失时显式声明数据缺口。要求 DSH >=0.4.0-alpha.1 与 Node >=24.9.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指标全部由纯函数确定性计算，报告逐数字可回溯（SHA-256 清单）
- 5 个工具：研究报告、快照卡、检索、2–8 只基金对齐比较、加权组合分析
- 数据源失败时渲染显式数据缺口，绝不编造数字
- 免 key 采集公开端点，支持 offline 模式零外联

## 适用场景

- 输入基金代码生成封存的可审计研究报告
- 对 2–8 只基金做共同截止日对齐比较
- 按给定权重分析基金组合的净值与持仓暴露

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L10: *Chinese public mutual fund research plugin for DeepSeek Harness: fund search, deterministic metrics, sealed Markdo
> L27: `dsh-fund-research` 是面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点礼貌采集数据，全部收益、波动、最大回撤、Sharpe、持仓集中度与风格指标由纯函数确定性计算，封
> L61: |**模型与上下文**|指标计算、图表生成与数字回溯均为确定性代码（0 模型心算）；`promptSection` 默认关闭|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-fund-research 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-18", "2026-12-26"]
    y-axis "stars" 71 --> 74
    line [73, 72, 73, 73]
```

2026-11-27 73 → 2026-12-26 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `24e18f194c2d` · [字段定义](../../DATASET.md)*
