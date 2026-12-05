# kenz1117/dsh-ui-usage-billing

⭐ 110 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**DSH 宿主的用量计费仪表盘插件：聚合真实用量并对账**

面向 DeepSeek Harness（DSH）宿主的插件，由服务端与浏览器端组成：从持久化会话日志增量聚合真实用量，按官方/直连/中转等通道归账，结合 models.dev 实时目录与内置 25 厂商 262 款模型单价（含 DeepSeek 分时段峰谷价）计算费用，提供八分区仪表盘、预算提醒、7 家官方余额与订阅额度查询及余额差对账。仅接受本机回环请求，默认只读、不注入系统提示。维护 DSH 0.1.2-alpha.1~0.2.3-alpha.3，通过 npm 或 DSH Community Market 安装。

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

- 用量从持久化会话日志实时聚合，账本可回退、损坏容错
- 内置 25 厂商 262 款模型计价目录，支持 DeepSeek 分时段峰谷价与历史调价分段
- 7 家官方余额与订阅额度展示，本地账本交叉对账
- 仅接受本机回环请求，默认只读、无图表库与外部 CDN

## 适用场景

- 查看 DSH 会话的费用、Token 与峰谷占比趋势
- 为不同模型设置预算与费用突增预警
- 对中转站与官方余额做交叉对账核验
- 低谷时段批量入队任务以利用峰谷计价

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: dsh-ui-usage-billing — 把每一分模型开销，看得清清楚楚
> L162: - **服务端**（`src/index.ts`）：注入 `webServer`、`sessionPersistence` 与 `credentials`，注册用量、定价、余额、订阅、中转站、完成提醒、工具开关及 `GET/PO
> L113: 当前维护 DSH `0.1.2-alpha.1` ~ `0.2.3-alpha.3` 的一份代码。正式版与预览版共享同一兼容矩阵：正式版使用 npm `latest`，预览版使用 `alpha`。当前 `latest` 指向 `

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-05"]
    y-axis "stars" 86 --> 112
    line [94, 88, 98, 99, 101, 102, 104, 106, 107, 108, 110, 110]
```

2026-11-02 94 → 2026-12-05 110（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b4da3bb95d03` · [字段定义](../../DATASET.md)*
