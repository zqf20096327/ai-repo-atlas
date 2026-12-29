# modelgo/dsh-modelgo-provider

⭐ 1,340 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**给 DSH 用户一个 Key 接入 ModelGo 多模型的插件**

DeepSeek Harness（DSH）的模型插件：填入一个 ModelGo API Key 后，DSH 模型选择器中出现 ModelGo 分组，列出 Key 可用的对话模型。功能包括 Key 连接状态显示、余额与额度查询、按服务商/模型/项目的本机会话用量统计与费用估算、模型管理与场景推荐、高峰时段提示、图像生成页签、连接自检与插件更新提示。界面提供中文与英文，用量数据仅存本机；费用为按官网价格的估算而非实际账单。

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

- 填一个 Key 在 DSH 模型选择器中接入 ModelGo 的对话模型
- 会话洞察按服务商、模型、项目展示本机用量、耗时与费用差额
- 模型管理页签可开关、搜索、改名，场景推荐最多三个模型
- 连接自检逐项检查网络、Key 和模型并提示下一步

## 适用场景

- 用一个 Key 在 DSH 中使用 ModelGo 聚合的多个模型
- 查看 DSH 会话的 Token 用量与估算费用
- 在对话中生成图片
- 排查模型连不上或 Key 无效的问题

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L8: DeepSeek Harness（DSH）的模型插件：填一个 ModelGo Key，就能在 DSH 里用 ModelGo 的模型。
> L63: |🤖 **在 DSH 里用 ModelGo 的模型**|模型选择器里多一组 ModelGo，列出你的 Key 能用的对话模型。|
> L86: - 对话请求发往 ModelGo（默认 `https://api.modelgo.ai`），带上你的 Key、对话内容和插件与 DSH 的版本号，再由 ModelGo 转给上游模型。

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 1473
    line [5, 425, 616, 754, 787, 930, 1077, 1212, 1340, 1340]
```

2026-12-18 5 → 2026-12-29 1,340（+1,335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6b52406380d1` · [字段定义](../../DATASET.md)*
