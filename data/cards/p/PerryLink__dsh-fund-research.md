# PerryLink/dsh-fund-research

⭐ 74 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-fund-research) · [官网](https://www.npmjs.com/package/dsh-fund-research) · 个人维护 · 中文 README

**给 DeepSeek Harness 用的中国公募基金研究报告生成插件**

面向 DeepSeek Harness 的社区插件：输入六位基金代码，从天天基金与东方财富公开端点采集数据，收益、波动、回撤、Sharpe、持仓集中度等指标由纯函数确定性计算（模型不做数值心算），产出带 SHA-256 清单与数字回溯表附录的版本化 Markdown 报告；上游数据缺失时显式渲染数据缺口。提供 5 个带 fund_ 前缀的工具、封存目录断点续跑与 offline 模式。要求宿主 DSH 特定版本与 Node 24.x，不提供投资建议与交易功能。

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

- 指标由确定性代码计算，封存前逐数字核查并生成回溯表附录
- 上游失败或字段缺失时显式声明数据缺口，不编造数字
- 支持多基金对齐比较、加权组合分析与断点续跑
- 免 key 免登录采集公开端点，12h 缓存与礼貌采集间隔

## 适用场景

- 输入基金代码生成可逐数字回溯的研究报告
- 对 2–8 只基金做共同截止日对齐比较
- 按给定权重计算基金组合净值与前十大暴露

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: *Chinese public mutual fund research plugin for DeepSeek Harness: fund search, deterministic metrics, sealed Markdo
> L27: `dsh-fund-research` 是面向 DeepSeek Harness 的中国公募基金研究插件：从天天基金与东方财富公开端点礼貌采集数据，全部收益、波动、最大回撤、Sharpe、持仓集中度与风格指标由纯函数确定性计算，封

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-fund-research 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-13", "2026-12-18", "2026-12-27"]
    y-axis "stars" 71 --> 74
    line [73, 72, 73, 73]
```

2026-11-28 73 → 2026-12-27 73（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c3f72738ecaf` · [字段定义](../../DATASET.md)*
