# xavier34s/ai-token

⭐ 560 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xavier34s/ai-token) · [官网](https://xavier34s.github.io/ai-token/) · 个人维护

**为 AI 模型消费提供统一计价单位 AIT 与本地预算网关**

以「1 AIT = 各主要实验室一百万 token 平均价格」为计价单位的项目：每日任务读取 OpenRouter 公开目录，经收集、按 3:1 提示/回答配比混合、取各实验室中位数、几何平均四步计算指数；同时提供本地网关，以 OpenAI chat 格式（含流式与工具调用）接入，用 Ed25519 签名与 SHA-256 哈希链账本实现 hold/settle 预算控制，各应用可分配独立预算 key。限制：仅支持文本与函数工具，账本由单一网关运营者写入，AIT 测试单位不可购买。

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

- 每日从 OpenRouter 目录四步计算 AIT 价格指数，结果与历史存于 JSON 文件
- 本地网关以 OpenAI chat 格式对外服务，支持按应用分配预算 key
- Ed25519 签名 + SHA-256 哈希链账本，附 Python 独立校验器
- 预算预扣机制：超额请求在调用模型前即被拒绝

## 适用场景

- 用统一单位比较各模型的百万 token 价格
- 为多个应用或 agent 分别设置消费预算并查看去向
- 本地持有 OpenRouter key，应用只接触可随时撤销的预算 key

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L86: The gateway speaks the OpenAI chat format, with streaming and function tools. Give each app or agent its own budget
> L44: You never sign a blank cheque. A **hold** names one request, one model and the most it may cost. The gateway can on

## 星数曲线

```mermaid
xychart-beta
    title "xavier34s/ai-token 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 559 --> 563
    line [562, 561, 560, 560]
```

2026-12-30 562 → 2027-01-02 560（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `85c79d8b7cc6` · [字段定义](../../DATASET.md)*
