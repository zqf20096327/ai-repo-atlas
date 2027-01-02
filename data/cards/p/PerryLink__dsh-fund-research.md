# PerryLink/dsh-fund-research

⭐ 74 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-fund-research) · [官网](https://www.npmjs.com/package/dsh-fund-research) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户生成可回溯中国公募基金研究报告的插件**

面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点采集数据（免 key、1000ms 礼貌间隔、12h 缓存），收益/波动/最大回撤/Sharpe/持仓集中度等指标由纯函数确定性计算而非模型心算，封存带 SHA-256 清单与数字回溯表附录的版本化 Markdown 报告；上游字段缺失时显式声明数据缺口。提供 5 个带 fund_ 前缀的工具与 /fund-research 命令，不提供投资建议或交易接口。安装需宿主 DSH >=0.4.0-rc.1 与 Node 指定版本。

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

- 指标由纯函数确定性计算（0 模型心算），每个数字可回溯
- 封存 snapshot.json + manifest.json，SHA-256 逐源校验与数字回溯表附录
- 5 个工具：研究报告、快照卡、检索、2–8 只基金对齐比较、加权组合分析
- 支持 offline 模式零外联复用本地快照与断点续跑

## 适用场景

- 输入基金代码生成可审计的研究报告
- 多只基金按共同截止日做对齐比较
- 按给定权重分析基金组合的净值与重仓暴露

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L31: `dsh-fund-research` 是面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点礼貌采集数据，全部收益、波动、最大回撤、Sharpe、持仓集中度与风格指标由纯函数确定性计算，封
> L65: |**模型与上下文**|指标计算、图表生成与数字回溯均为确定性代码（0 模型心算）；`promptSection` 默认关闭|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-fund-research 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-18", "2026-12-28", "2027-01-02"]
    y-axis "stars" 71 --> 75
    line [73, 72, 73, 74, 74]
```

2026-12-03 73 → 2027-01-02 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `592cfd8ae8e4` · [字段定义](../../DATASET.md)*
