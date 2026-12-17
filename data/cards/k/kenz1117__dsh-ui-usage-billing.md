# kenz1117/dsh-ui-usage-billing

⭐ 114 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**DeepSeek Harness 宿主的 LLM 用量计费仪表盘插件**

面向 DSH（DeepSeek Harness）宿主的插件，从持久化会话日志实时聚合真实用量，生成可对账的费用账本：按官方/直连/中转/未知通道归账，内置 25 厂商 241 款模型单价并对接 models.dev 实时目录，支持 DeepSeek 分时峰谷计价、7 家官方余额与订阅额度查询、余额差交叉对账、预算提醒与 CSV/JSON 导出。通过 dsh plugin 命令或 DSH Community Market 安装，需宿主提供 sessionPersistence 服务；全部端点仅限本机回环访问，无图表库与外部 CDN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从持久化会话日志实时聚合用量，官方余额与本地账本交叉对账
- 内置 25 厂商 241 款模型价目，支持 DeepSeek 分时峰谷分段计价与自定义单价
- 覆盖 DeepSeek/Kimi/智谱 GLM 等官方余额与 Coding Plan 订阅额度
- 通过 dsh plugin 命令或 Community Market manifest 安装，HTTP 端点仅限回环访问

## 适用场景

- 查看我在 DSH 里各模型、各通道的真实花费与趋势
- 对账官方余额与本地账本的偏差
- 按峰谷时段安排低谷任务队列省钱
- 为未收录模型补设自定义单价

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: dsh-ui-usage-billing — 把每一分模型开销，看得清清楚楚
> L21: 市面计费插件大多停在「token 数 × 单价」。dsh-ui-usage-billing 把计费做成一条**可对账的账本链路**——用量是真的、价格是活的、峰谷跟着模型走。
> L118: dsh plugin --profile web add npm:@kenz1117/dsh-ui-usage-billing@1.8.15

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 8 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 105 --> 113
    line [106, 107, 108, 110, 111, 112, 111, 111]
```

2026-11-18 106 → 2026-12-17 111（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3bba627ca16a` · [字段定义](../../DATASET.md)*
