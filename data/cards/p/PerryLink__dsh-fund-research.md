# PerryLink/dsh-fund-research

⭐ 73 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-fund-research) · [官网](https://www.npmjs.com/package/dsh-fund-research) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户生成可回溯的中国公募基金研究报告**

面向 DeepSeek Harness 的社区插件：输入六位基金代码，从天天基金/东方财富公开端点采集数据，业绩拆解、持仓穿透、风格归因等指标全部由代码确定性计算而非模型生成，封存前将每个数字对照快照核查，报告与快照、manifest 一起写入版本化目录。数据失败时显式声明缺口、不填数；支持离线模式、asOf 截点、断点续跑、多基金 fan-out 与只读复核。声明仅供研究、不构成投资建议。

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

- 数字回溯表附录：数值 ↔ 快照 JSON 路径 ↔ 核查结论
- 指标由纯函数确定性计算，计算不经模型
- 数据源失败/降级时显式声明数据缺口
- 五个工具：fund_research / fund_snapshot / fund_search / fund_compare / fund_portfolio

## 适用场景

- 输入基金代码让 agent 产出一份可审计的研究报告
- 对比 2–8 只基金或分析自定义权重的组合
- 离线复现已封存的历史报告

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金 / 东方财富公开端点礼貌采集，指标全部由代码确定性计算，报告与源快照一起封存进工作区——仅供研究，不构成投资建议。
> L44: 给模型一个六位基金代码，`dsh-fund-research` 会采集这只基金的公开数据、跑一套确定性指标、在封存前把每个关键数字对照源快照核查一遍，然后把报告连同快照、采集记录与清单一起写进工作区。报告附录里每个数字都有「数值 
> L132: - **`fund_research` 工具** —— 输入基金代码，产出版本化 Markdown 研究报告：概览、业绩拆解、持仓穿透、风格归因（简版）、经理画像、同类/指数基准对比、风险与缺口声明、免责声明，以及**数字回溯表

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-fund-research 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-13", "2026-12-18", "2026-12-22"]
    y-axis "stars" 71 --> 74
    line [72, 73, 72, 73, 73]
```

2026-11-23 72 → 2026-12-22 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5878f3590d3d` · [字段定义](../../DATASET.md)*
