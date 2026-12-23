# PerryLink/dsh-fund-research

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-fund-research) · [官网](https://www.npmjs.com/package/dsh-fund-research) · 个人维护 · 中文 README

**中国公募基金研究插件：输入基金代码产出可回溯报告**

面向 DeepSeek Harness 的中国公募基金研究插件，提供 5 个工具：单基金完整研究、轻量快照卡、基金检索、2–8 只基金对齐比较与加权组合分析。数据从天天基金与东方财富公开端点免 key 采集，指标由纯函数确定性计算，封存为带 SHA-256 清单与数字回溯表附录的版本化 Markdown 报告；数据缺失时显式渲染「数据缺口」而非由模型补数。支持 offline 模式、断点续跑与只读复核 job，不提供投资建议或交易功能。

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

- 指标由纯函数确定性计算，0 模型心算，报告含数字回溯表附录与逐源 SHA-256
- 每次封存写入独立版本目录，绝不覆盖历史，支持断点续跑
- 上游源失败或字段缺失时显式声明「数据缺口」，不编造数字
- offline 模式复用本地快照零外联，默认 1000ms 礼貌采集间隔

## 适用场景

- 输入六位基金代码生成业绩拆解与持仓穿透的研究报告
- 对 2–8 只基金做共同截止日的对齐比较
- 按给定权重计算基金组合净值与前十大暴露

## 场景标签

`工作流自动化` `金融量化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L10: *Chinese public mutual fund research plugin for DeepSeek Harness: fund search, deterministic metrics, sealed Markdo
> L26: `dsh-fund-research` 是面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点礼貌采集数据，全部收益、波动、最大回撤、Sharpe、持仓集中度与风格指标由纯函数确定性计算，封
> L60: |**模型与上下文**|指标计算、图表生成与数字回溯均为确定性代码（0 模型心算）；`promptSection` 默认关闭|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f305939e54eb` · [字段定义](../../DATASET.md)*
