# kenz1117/dsh-ui-usage-billing

⭐ 116 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**DeepSeek Harness 用量计费仪表盘插件：真实账本、峰谷计价**

为 DeepSeek Harness（DSH）宿主提供的用量计费插件，由服务端（Node）与浏览器端组成。用量从持久化会话日志增量聚合，官方余额与本地账本交叉对账；计价结合 models.dev 实时目录与内置 25 厂商 262 款模型目录，支持 DeepSeek 分时峰谷价、自定义单价与实时汇率。仪表盘含概览/队列/账单/用量/趋势/智能体/费率/设置八个分区，提供预算提醒、低谷任务队列与 CSV/JSON 导出。依赖 DSH 宿主（0.1.2-alpha.1 ~ 0.3.0-rc.5），通过 dsh plugin add 或插件市场安装。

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

- 用量从持久化会话日志实时聚合，官方余额与本地账本交叉对账
- 内置 25 厂商 262 款模型价目，DeepSeek 按官方变更节点分段计价
- 峰谷/订阅额度自动识别切档提醒，低谷任务队列
- 无图表库、无外部 CDN，默认只读、端点仅限回环访问

## 适用场景

- 在 DSH 中查看每个会话、工作区、中转站的真实模型开销
- DeepSeek 分时计价下安排低谷任务并跟踪节省金额
- 多家中转站/官方账号并存时核对账单与余额差异
- 为模型调用设置全局与按模型预算并接收档位提醒

## 场景标签

 · 领域:LLM 基础设施/成本监控

## 证据(README 行号)

> L1: dsh-ui-usage-billing — 把每一分模型开销，看得清清楚楚
> L112: ## 🚀 快速开始
> L163: - **服务端**（`src/index.ts`）：注入 `webServer`、`sessionPersistence` 与 `credentials`，注册用量、定价、余额、订阅、中转站、完成提醒、工具开关及 `GET/PO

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ac59af58d10a` · [字段定义](../../DATASET.md)*
