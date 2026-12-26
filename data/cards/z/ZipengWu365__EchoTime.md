# ZipengWu365/EchoTime

⭐ 23 · HTML · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ZipengWu365/EchoTime) · [官网](https://zipengwu365.github.io/EchoTime/) · 个人维护 · 中文 README

**时间序列可解释相似性比较库，输出人类可读与 agent 可用报告**

EchoTime（PyPI 包名 echotime）提供时间序列与时间序列数据集的结构级比较：对整段信号或宽表/不规则长表数据计算聚合相似分与分量诊断，解释匹配或不匹配的原因，输出英文摘要、可分享 HTML 报告与紧凑 JSON。弹性距离支持 exact/fast 两种模式及 window 边界。聚合分为加权诊断摘要而非校准概率（README 明示限制）。附带静态 playground、Colab 笔记本与本地 demo 服务器，并提供面向 function calling/MCP 的稳定包装器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 时间序列与数据集级结构比较，含分量诊断与滚动相似性分解
- 输出可分享 HTML 报告与 agent-ready 稳定 JSON envelope
- 弹性距离 exact/fast 双模式，支持 window 路径约束
- 提供 ts_profile/ts_compare/ts_route 包装器与 OpenAI function schema、MCP 工具描述

## 适用场景

- 比较两条信号或两个数据集是否结构上相似到可以迁移直觉
- 处理带缺失与不规则时间戳的纵向数据而不强造规则网格
- 把相似性判定结果以 JSON 形式交给 agent 或同事
- 用快筛加精算流程在大规模候选对中先 shortlist 再复核

## 场景标签

 · 领域:科研/数据分析工具

## 证据(README 行号)

> L16: **EchoTime** is an **explainable time-series similarity package for humans and agents.** It is built for the moment
> L257: All wrappers ship an explicit input contract and a stable success/error envelope. They are meant to be the smalles
> L276: Use EchoTime first when you need **explainable structural similarity and comparison**.

## 星数曲线

```mermaid
xychart-beta
    title "ZipengWu365/EchoTime 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-27 22 → 2026-12-26 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `3f006136d0e3` · [字段定义](../../DATASET.md)*
