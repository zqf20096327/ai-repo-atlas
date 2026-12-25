# modelgo/dsh-modelgo-provider

⭐ 930 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**给 DSH 用户的 ModelGo 模型插件：一个 Key 接入 100+ 模型**

DeepSeek Harness（DSH）的模型插件：填入一个 ModelGo API Key 后，DSH 模型选择器中新增 ModelGo 模型分组，请求经 ModelGo 网关转发给上游模型。插件提供连接状态显示、余额与额度查看、模型管理（开关/搜索/改名）、场景推荐、按天/模型/项目的用量统计与费用估算、高峰加价提示、对话内图像生成（默认关闭）以及网络/Key/模型的连接自检。要求 DSH 0.2.1–0.4.x；命令行版 0.2.3 起需 Node.js 24.x（24.22.3+）或 26.13.1+。用量记录仅存本机，费用为估算非实际账单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 ModelGo Key 在 DSH 模型选择器中启用一组对话模型
- 余额、预算明细与按天/模型/项目的用量统计与费用估算
- 模型管理页签控制选择器显示，场景推荐每场景最多三个模型
- 连接自检逐项检查网络、Key 和模型

## 适用场景

- 在 DSH 里通过一个 Key 使用 ModelGo 的多家上游模型
- 跟踪 AI 对话的用量与费用支出
- 对话中直接生成图片

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L8: DeepSeek Harness（DSH）的模型插件：填一个 ModelGo Key，就能在 DSH 里用 ModelGo 的模型。
> L63: |🤖 **在 DSH 里用 ModelGo 的模型**|模型选择器里多一组 ModelGo，列出你的 Key 能用的对话模型。|
> L85: - 对话请求发往 ModelGo（默认 `https://api.modelgo.ai`），带上你的 Key、对话内容和插件与 DSH 的版本号，再由 ModelGo 转给上游模型。

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 0 --> 1022
    line [5, 425, 616, 754, 787, 930]
```

2026-12-18 5 → 2026-12-25 930（+925）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `039efa7377b3` · [字段定义](../../DATASET.md)*
