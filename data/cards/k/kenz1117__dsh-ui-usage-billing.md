# kenz1117/dsh-ui-usage-billing

⭐ 120 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供用量计费仪表盘的插件**

面向 DSH（DeepSeek Harness）宿主的计费插件，由服务端与浏览器端组成：服务端读取宿主持久化会话日志聚合真实用量，浏览器端渲染含概览、队列、账单、用量、趋势、智能体、费率、设置八分区的仪表盘。内置 25 厂商 241 款模型单价目录，叠加 models.dev 实时目录与自定义单价，支持 DeepSeek 分时峰谷计价、7 家官方余额查询与订阅额度识别、余额差对账与预算提醒。通过 dsh plugin add 或 DSH Community Market 安装，依赖 DSH 宿主 0.1.2-alpha.1~0.4.1-alpha.1。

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

- 从持久化会话日志实时聚合用量，支持空快照与损坏容错
- 内置 25 厂商 241 款模型价格目录，叠加 models.dev 实时目录与自定义单价
- DeepSeek 分时段峰谷计价，价格调整不回写旧账
- DeepSeek/Kimi/智谱 GLM/腾讯云 TokenHub 等 7 家官方余额与订阅额度同屏展示

## 适用场景

- 查看各会话、工作区、中转站的 LLM 费用明细与趋势
- 按预算和余额设置分档提醒
- 对中转站账单与官方余额做交叉对账
- 在低谷时段队列执行批量任务以降低费用

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: dsh-ui-usage-billing — 把每一分模型开销，看得清清楚楚
> L89: - **官方余额**：覆盖 DeepSeek、Kimi、阶跃星辰、硅基流动、xAI、智谱 GLM、腾讯云 TokenHub，并按近 7 天消耗估算可用天数。DeepSeek 开放平台余额通过 API Key 查询。登录钱包是可选服
> L164: - **服务端**（`src/index.ts`）：注入 `webServer`、`sessionPersistence` 与 `credentials`，注册用量、定价、余额、订阅、中转站、完成提醒、工具开关及 `GET/PO

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 109 --> 121
    line [110, 111, 112, 111, 114, 115, 116, 117, 118, 120, 120]
```

2026-12-03 110 → 2027-01-01 120（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8f3b4e1bbb10` · [字段定义](../../DATASET.md)*
