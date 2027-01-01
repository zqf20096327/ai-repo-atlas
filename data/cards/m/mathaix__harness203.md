# mathaix/harness203

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mathaix/harness203) · [官网](https://claramap.com) · 组织维护

**浏览器 AI 助手 Chrome 扩展，用自有模型研究总结抽取网页**

基于 Pi 运行时的开源 agent harness，以 Chrome 扩展形式在本地浏览器运行。它将模型与浏览器原生工具结合，使模型能读取、理解并操作网页：导航、点击按钮、填写表单、抽取结构化数据、修改页面布局、跨多标签页工作，全程在用户现有登录会话内执行。用户可自选模型（Claude/OpenAI/Gemini/OpenRouter/本地模型），通过 MCP 接入外部服务，创建可复用技能（skills）、录制例行任务（routines）回放、编写 JavaScript 工具扩展；本地管理权限、审批与执行追踪。当前为实验性版本，需从源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 循环在 Chrome 扩展内本地运行，模型请求直连用户所选模型
- 支持 skills、hooks、routines、JavaScript 自定义工具与 MCP 服务器扩展
- DOM 行直接抽取为表格，可搜索排序导出 CSV 或发 webhook
- 权限审批与本地运行追踪（tracing）机制

## 适用场景

- 总结商品页的负面评论并按主题归类
- 对比多个定价页并计算报价
- 把会议日程页转成演讲者清单 CSV
- 录制供应商库存查询并换货号回放

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Harness203 is an open-source agent harness that runs as a Chrome extension.
> L31: Harness203 is an **open-source agent harness** that runs locally in your browser as a Chrome extension. Built on **
> L35: Harness203 manages permissions, approvals and execution traces, giving you visibility into what the agent does at e

## 星数曲线

```mermaid
xychart-beta
    title "mathaix/harness203 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-28", "2027-01-01"]
    y-axis "stars" 4 --> 24
    line [5, 9, 11, 14, 15, 17, 18, 22, 23, 23]
```

2026-12-10 5 → 2027-01-01 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `56faea0f873b` · [字段定义](../../DATASET.md)*
