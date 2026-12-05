# bitrouter/bitrouter

⭐ 243 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/bitrouter/bitrouter) · [官网](https://bitrouter.ai) · 组织维护

**本地部署的 LLM 网关：为 agent 工作负载提供可审计的模型路由**

用 Rust 编写的可部署模型网关，运行在本地并暴露 OpenAI 兼容 API，agent 将 base URL 指向本地实例后用 `bitrouter/auto` 选择器按策略路由到多个模型。路由策略存放在用户自有文件中，可检查、可 diff，需操作者显式发布才生效；支持跨协议路由（OpenAI 与 Anthropic 消息格式）、通过 `bitrouter mcp` 配置上游 MCP 服务器，以及安装 BRO 本地代理执行任务与 ACP 适配。提供 cargo 源码安装与各平台安装包，另有 BitRouter Cloud 托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，`bitrouter/auto` 自动路由选择器
- 路由策略存于本地文件，可 diff、显式发布才生效
- 跨协议路由：OpenAI Chat/Responses 与 Anthropic Messages
- BYOK 或 BitRouter Cloud 免 key，支持订阅登录（Claude Pro/Max、Copilot、Codex）

## 适用场景

- 为 coding agent 配置按成本/优先级路由的模型网关
- 在多提供商之间为模型请求做回退与故障重试
- 通过本地文件策略审计和控制 agent 的模型选择

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **A deployable model gateway with inspectable routing policies.**
> L30: BitRouter runs locally and exposes an OpenAI-compatible API, so existing agents and tools can switch over with mini
> L44: One Rust router sits between your agents and every model provider. Extend it

## 星数曲线

```mermaid
xychart-beta
    title "bitrouter/bitrouter 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-05"]
    y-axis "stars" 234 --> 244
    line [236, 235, 239, 240, 242, 243, 243]
```

2026-11-02 236 → 2026-12-05 243（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ff73320e2107` · [字段定义](../../DATASET.md)*
