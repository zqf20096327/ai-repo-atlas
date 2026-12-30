# kenz1117/dsh-ui-usage-billing

⭐ 120 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**给 DSH 宿主提供 LLM 用量计费仪表盘的插件**

DeepSeek Harness（DSH）的用量计费插件，由服务端与浏览器端组成：服务端遍历宿主持久化会话日志聚合真实用量并维护独立账本，浏览器端渲染八个分区的仪表盘（概览/队列/账单/用量/趋势/智能体/费率/设置）。计价依赖 models.dev 实时目录、内置 25 厂商 262 款模型目录与自定义单价，支持 DeepSeek 分时峰谷价、订阅额度与 7 家官方余额对账。限制：仅作为 DSH 插件运行，部分余额读取路径尚待实机验收，未收录模型费用记 0 或标估算。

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

- 从持久会话日志聚合真实用量，账本可交叉对账
- 内置 25 厂商 262 款模型价格目录，支持自定义单价与按中转站分价
- DeepSeek 分时峰谷分段计价，调价不回写旧账
- 覆盖 DeepSeek/Kimi/智谱 GLM/腾讯云 TokenHub 等 7 家官方余额查询

## 适用场景

- 查看我在 DSH 中各会话、项目、工作区的模型花费
- 监控 DeepSeek 峰谷时段费用并获得切档提醒
- 对账官方余额与本地账本，发现扣费偏差
- 按预算设置分档提醒与费用突增归因

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: dsh-ui-usage-billing — 把每一分模型开销，看得清清楚楚
> L159:   ├─ GET /api/billing/usage-stats ────────▶ ├─ sessionPersistence 遍历持久化会话日志
> L163: - **服务端**（`src/index.ts`）：注入 `webServer`、`sessionPersistence` 与 `credentials`，注册用量、定价、余额、订阅、中转站、完成提醒、工具开关及 `GET/PO

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 109 --> 121
    line [110, 111, 112, 111, 114, 115, 116, 117, 118, 120]
```

2026-12-01 110 → 2026-12-30 120（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `720a10c04aac` · [字段定义](../../DATASET.md)*
