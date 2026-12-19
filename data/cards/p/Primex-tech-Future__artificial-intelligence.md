# Primex-tech-Future/artificial-intelligence

⭐ 29 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Primex-tech-Future/artificial-intelligence) · 个人维护

**Stellar/Soroban 链上数据的 LLM 分析服务与 SDK**

面向 Stellar/Soroban 生态的 AI 工具包，含两部分：Python 的 FastAPI 服务读取 Horizon 与 Soroban RPC 数据，产出 LLM 分析——网络健康摘要、合约事件解码总结、自然语言问答、巨鲸转账提示与账本异常标记；TypeScript 提供类型化客户端 SDK（尚未发布到 npm，需从源码构建）。内置 static 离线桩与 openai provider，支持任意 OpenAI 兼容 /chat/completions 端点，提供 API key 鉴权与滑动窗口限流，Docker 可一键启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 Horizon/Soroban RPC 数据生成 LLM 驱动的网络健康摘要与合约事件解码
- 自然语言问答可将解码后的合约事件作为上下文注入 prompt
- 账本异常检测输出确定性 flags（ledger_lag、stalled_ingestion 等）与巨鲸转账扫描
- 双 provider：离线 static 桩与任意 OpenAI 兼容 /chat/completions 端点

## 适用场景

- 用自然语言查询 Stellar 网络状态与合约事件
- 监控 Soroban 合约事件并生成摘要
- 对巨鲸转账和账本异常设置告警阈值

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: - **`python/`** — `stellar-ai`, a FastAPI service and agent core that reads
> L13:  Stellar Horizon and Soroban RPC data and produces LLM-powered analysis.
> L88: |`POST`|`/api/v1/chat`|yes|Natural-language query through an agent.|

## 星数曲线

```mermaid
xychart-beta
    title "Primex-tech-Future/artificial-intelligence 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-03", "2026-12-19"]
    y-axis "stars" 11 --> 30
    line [12, 29, 29]
```

2026-11-20 12 → 2026-12-19 29（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `84e1ed3ab753` · [字段定义](../../DATASET.md)*
