# kenz1117/dsh-ui-usage-billing

⭐ 120 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**DSH 宿主的用量计费仪表盘插件：账本化统计模型开销**

面向 DeepSeek Harness（DSH）宿主的用量计费插件，由服务端与浏览器端组成：服务端经 sessionPersistence 遍历持久化会话日志聚合真实用量，浏览器端渲染八分区仪表盘（概览/队列/账单/用量/趋势/智能体/费率/设置）。内置 25 厂商 241 款模型单价目录并对接 models.dev 实时目录，支持 DeepSeek 分时峰谷分段计价、7 家官方余额查询与本地账本交叉对账。安装需宿主版本在兼容矩阵范围内，`dsh plugin add` 需显式 --profile。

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

- 从持久化会话日志实时聚合真实用量，官方余额与本地账本交叉对账
- 内置 25 厂商 241 款模型价格目录，对接 models.dev 实时目录与实时汇率
- DeepSeek 分时峰谷分段计价，调价不回写历史账目
- 支持 7 家官方余额与订阅额度（Kimi、智谱 GLM、腾讯云 TokenHub 等）查询

## 适用场景

- 统计 DSH 会话的真实 token 消耗与费用
- 按峰谷时段核算 DeepSeek 按量支出
- 对账官方余额、中转站额度与本地账本差异
- 为多厂商模型维护自定义单价表

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: 市面计费插件大多停在「token 数 × 单价」。dsh-ui-usage-billing 把计费做成一条**可对账的账本链路**——用量是真的、价格是活的、峰谷跟着模型走。
> L155: 插件由服务端与浏览器端两部分组成：
> L164: - **服务端**（`src/index.ts`）：注入 `webServer`、`sessionPersistence` 与 `credentials`，注册用量、定价、余额、订阅、中转站、完成提醒、工具开关及 `GET/PO

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 109 --> 121
    line [110, 111, 112, 111, 114, 115, 116, 117, 118, 120, 120]
```

2026-12-02 110 → 2026-12-31 120（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3ad5386e9bff` · [字段定义](../../DATASET.md)*
