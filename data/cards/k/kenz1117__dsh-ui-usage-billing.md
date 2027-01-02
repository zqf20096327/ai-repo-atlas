# kenz1117/dsh-ui-usage-billing

⭐ 120 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**给 DSH 宿主用户的 LLM 用量计费仪表盘插件**

作为 DeepSeek Harness 的插件运行，由服务端（Node）与浏览器端两部分组成：从宿主持久化会话日志增量聚合真实用量，内置 28 家厂商 316 款模型的价格目录，可从 models.dev 刷新，支持按中转站自定义单价；按调用发生时刻的规则判定 DeepSeek 分时峰谷档位，读取 7 家厂商官方余额与订阅额度并做余额差对账。仅展示统计，默认只读、不注入系统提示。安装依赖 DSH 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从持久化会话日志实时聚合用量，官方余额与本地账本交叉对账
- 内置 28 家厂商 316 款模型价格目录，支持 models.dev 刷新与自定义单价
- DeepSeek 分时峰谷判档与中国法定节假日表（覆盖 2027 年）
- 低谷任务队列、预算提醒与 CSV/JSON 导出

## 适用场景

- 统计我在 DSH 中调用各模型的真实费用
- 跟踪各厂商订阅额度与官方余额
- 按峰谷时段规划低谷任务队列省钱

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: dsh-ui-usage-billing — 把每一分模型开销，看得清清楚楚
> L23: 市面计费插件大多停在「token 数 × 单价」。dsh-ui-usage-billing 把计费做成一条**可对账的账本链路**——用量是真的、价格是活的、峰谷跟着模型走。
> L124: dsh plugin --profile web add npm:@kenz1117/dsh-ui-usage-billing@1.8.19

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 109 --> 121
    line [110, 111, 112, 111, 114, 115, 116, 117, 118, 120, 120]
```

2026-12-04 110 → 2027-01-02 120（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `f8369ff15d55` · [字段定义](../../DATASET.md)*
