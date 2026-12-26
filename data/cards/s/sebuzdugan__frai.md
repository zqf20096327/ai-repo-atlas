# sebuzdugan/frai

⭐ 54 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/sebuzdugan/frai) · [官网](https://frai.cc) · 个人维护

**AI agent 行为规则测试 CLI：记录工具调用并出签名报告**

FRAI 以代理形式置于 agent 与其工具之间，模拟客户发起退款请求，记录每一次工具调用，用普通代码统计 100 次运行中规则被违反的次数，并输出带签名的证据文件供离线复核。通过四个 HTTP 端点接入任意语言的 agent，需要提供带假数据的测试副本；目前支持两条规则（大额退款人工审批、工具调用写入日志）。纯本地运行，无 API key，裁决不由 AI 模型做出。限制：仅测试副本、看不到绕过代理的调用、许可有效期 1,000 次/30 天。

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

- 工具调用代理记录 agent 实际行为而非其自述
- 50 次开/关审批步骤的对照运行与三种判定（Holds/Fails/Too close to call）
- 生成签名证据文件，可离线重算每次运行
- npx 运行，本地执行，无 API key，判定为普通代码

## 适用场景

- 上线前验证退款 agent 是否总会等待人工审批
- 向买家提供可离线核验的签名测试证据
- 在 CI 中让不满足规则的构建退出失败

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: FRAI sits between your agent and its tools. It plays the customer, records every tool call, and counts how often a r
> L11: Open source. Runs on your machine. No API key, and no AI model decides the result.
> L211: - **For engineers:** the adapter contract, the file format, the commands.

## 星数曲线

```mermaid
xychart-beta
    title "sebuzdugan/frai 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 53 --> 55
    line [54, 54]
```

2026-11-27 54 → 2026-12-26 54（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `830f09bbe7fb` · [字段定义](../../DATASET.md)*
