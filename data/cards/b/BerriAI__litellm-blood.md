# BerriAI/litellm-blood

⭐ 12 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BerriAI/litellm-blood) · 组织维护

**面向网关开发者的双实现基准：Blood 与 Rust 版网关核心对比**

将 LiteLLM-Labs/litellm-rust 的网关核心用 Blood 与 Rust 两种语言按相同行为实现两次并互相基准测试。两个网关读取同一 config.yaml，提供相同的路由：Anthropic /v1/messages 与 OpenAI /v1/responses 兼容端点、master_key 与 API 密钥管理、MCP 服务器路由、流式响应转发。明确列出未重建的部分（Postgres 状态、沙箱、UI、CLI 向导），测试与基准通过本地 mock-provider 进行，不调用真实供应商。构建需 Blood 0.0.23、Rust 与 clang 18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 config.yaml 驱动的 Blood 与 Rust 双实现网关
- 兼容 Anthropic /v1/messages 与 OpenAI /v1/responses 路由
- parity.py 对两个网关发送相同请求并比对差异
- 测试与基准使用本地 mock-provider，不调用真实供应商

## 适用场景

- 对比 Blood 与 Rust 在相同网关行为下的性能差异
- 以 mock 上游验证网关路由与错误行为的一致性
- 研究 litellm-rust 网关核心的路由与鉴权实现

## 场景标签

 · 领域:LLM 基础设施/推理网关

## 证据(README 行号)

> L3: The gateway core of LiteLLM-Labs/litellm-rust built
> L11: Both gateways read the same `config.yaml` (litellm-rust's format) and serve the same routes.
> L45: ## Build and run

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm-blood 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-31 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `07ce809ce88a` · [字段定义](../../DATASET.md)*
