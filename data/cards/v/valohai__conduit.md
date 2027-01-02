# valohai/conduit

⭐ 13 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/valohai/conduit) · [官网](https://docs.valohai.com/) · 组织维护

**给开发者本地代理记录 LLM API token 用量与成本**

Rust 编写的单二进制本地代理，置于代码与 LLM provider 之间：将 SDK 的 base URL 指向 Conduit 即可拦截 API 调用并转发到配置的 provider，无需修改代码。在终端 UI 中展示每次调用的 token 消耗，调用记录写入 SQLite，内置 OpenAI/Anthropic 价格表估算费用，支持自定义定价，可发送数据到 Valohai LLM 做进一步成本分析。启动代理前需在 conduit.toml 中定义至少一个 provider。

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

- 零代码改动：将 SDK base URL 指向代理即可追踪用量
- 终端 UI 逐调用展示 token 消耗与成本
- 内置 OpenAI/Anthropic 价格表，可按模型前缀自定义定价
- 调用记录存入 SQLite，支持缓存读写计价与长提示加价规则

## 适用场景

- 本地开发时追踪每次 LLM API 调用的 token 花费
- 统一管理多个 LLM provider 的代理接入
- 将用量数据送入 Valohai LLM 做成本分析

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: Conduit is a local proxy that sits between your code and LLM providers
> L16: - view the token consumption of each API call in a terminal UI
> L83: **Once Conduit is running, point your SDK's base URL at it.** The URL is `http://<proxy-address>/<provider_key>` wh

## 星数曲线

```mermaid
xychart-beta
    title "valohai/conduit 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1dd66fef17b5` · [字段定义](../../DATASET.md)*
