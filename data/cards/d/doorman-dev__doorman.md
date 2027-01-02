# doorman-dev/doorman

⭐ 250 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/doorman-dev/doorman) · [官网](https://doorman.dev) · 组织维护

**团队 AI/API 网关：统一密钥、预算与支出管控**

以 Rust 实现的 AI 与 API 网关，面向团队自托管部署。AI 部分提供个人 dk_ 密钥、按人/组/层级/API 的美元或 token 预算、按人与模型的支出统计、密钥与个人数据的脱敏护栏，以及覆盖 OpenAI、Anthropic、Gemini、Azure OpenAI 及 OpenAI 兼容模型的单一端点、故障备份供应商与模型白名单。同时提供 REST/SOAP/GraphQL/gRPC 的 API 网关能力（配额、限流、熔断、版本化与弃用日期）。单容器运行，内存模式或 MongoDB+Redis 多实例模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 个人 dk_ 密钥与按人/组/层级的美元/token 预算控制
- 统一端点接入 OpenAI、Anthropic、Gemini、Azure OpenAI 及 OpenAI 兼容模型
- 提示词与响应中的密钥和个人数据脱敏护栏
- 单容器 Rust 网关，支持 amd64/arm64 多架构镜像

## 适用场景

- 为团队成员分发个人 AI 密钥并设置美元预算
- 统计团队按人、模型、供应商的 AI 支出
- 在自建基础设施内脱敏提示词中的敏感信息
- 以一套策略统一管理 REST、GraphQL、gRPC 接口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: ### The AI gateway for teams: keys, budgets and spend in one place.
> L59: - One endpoint for OpenAI, Anthropic, Gemini, Azure OpenAI and any OpenAI-compatible model
> L66: - One container: a Rust gateway with the dashboard built in

## 星数曲线

```mermaid
xychart-beta
    title "doorman-dev/doorman 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-23", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 245 --> 251
    line [246, 247, 248, 249, 250, 250]
```

2026-12-04 246 → 2027-01-02 250（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `07d28a297683` · [字段定义](../../DATASET.md)*
