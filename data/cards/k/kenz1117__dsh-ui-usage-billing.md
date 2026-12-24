# kenz1117/dsh-ui-usage-billing

⭐ 116 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**DSH 宿主的用量计费仪表盘插件：真实聚合 LLM 开销账本**

面向 DeepSeek Harness（DSH）宿主的插件，由服务端（Node）与浏览器端两部分组成：服务端增量读取持久化会话日志聚合真实用量，维护独立账本并提供计价、余额、订阅、任务队列等回环 HTTP 端点；浏览器端渲染八分区仪表盘（概览/队列/账单/用量/趋势/智能体/费率/设置）。内置 25 厂商 241 款模型单价并对接 models.dev 实时目录，支持 DeepSeek 分时峰谷分段计价、实时汇率折算、自定义单价、预算提醒与 CSV/JSON 导出；默认只读、端点限本机访问。限制：依赖宿主提供 sessionPersistence 等服务，部分厂商单价为估算口径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从持久化会话日志实时聚合用量，账本可回退、损坏容错
- 内置 25 厂商 241 款模型价格 + models.dev 实时目录 + 自定义单价
- DeepSeek 分时峰谷分段计价，调价不回写旧账
- 7 家官方余额、订阅额度与本地账本交叉对账

## 适用场景

- 统计并下钻查看我在 DSH 中的模型调用费用与 Token 用量
- 在高峰/低谷时段切换前收到费用提醒并排队低谷任务
- 对账官方余额与本地账本，发现计费偏差
- 按模型、通道、中转站导出 CSV 费用报表

## 场景标签

`LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L1: dsh-ui-usage-billing — 把每一分模型开销，看得清清楚楚
> L163: - **服务端**（`src/index.ts`）：注入 `webServer`、`sessionPersistence` 与 `credentials`，注册用量、定价、余额、订阅、中转站、完成提醒、工具开关及 `GET/PO
> L164: - **浏览器端**（`src/client/`）：请求上述接口渲染仪表盘，通过 `llm.models` 探测各厂商连接状态。真实数据到达前显示全零空快照，不展示伪造样本。

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 109 --> 117
    line [110, 111, 112, 111, 114, 115, 116, 116]
```

2026-11-25 110 → 2026-12-24 116（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `455f65153990` · [字段定义](../../DATASET.md)*
