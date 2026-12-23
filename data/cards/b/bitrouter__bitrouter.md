# bitrouter/bitrouter

⭐ 245 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bitrouter/bitrouter) · [官网](https://bitrouter.ai) · 组织维护

**面向开发者的 OpenAI/Anthropic 兼容推理网关与路由器**

以 Rust 编写的独立网关服务：运行一个网关即可接入多个模型与 provider，客户端通过 OpenAI Chat Completions、Responses 或 Anthropic Messages 三种协议连接，支持跨协议路由与按优先级的 provider 回退，路由策略以文件形式保存、显式发布。通过 GitHub Releases 提供各平台独立二进制，也可用 cargo 从源码构建。提供 CLI 发起请求、模型选择器、可选 MCP 上游工具与独立的 BRO 本地 harness。托管云端凭证获取不随开源版本分发。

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

- OpenAI 与 Anthropic 协议兼容，一个网关服务多种客户端 SDK
- 跨协议路由与基于优先级的 provider 回退
- 路由策略保存在用户自己的文件中，需显式发布生效
- 提供 /bitrouter Agent Skill 与 npx 安装方式辅助配置

## 适用场景

- 在本地统一接入多个 provider 的 API key 并做回退路由
- 让现有 OpenAI/Anthropic SDK 客户端通过同一网关切换模型
- 按策略文件做可审查的模型路由与成本控制

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **OpenAI- and Anthropic-compatible inference gateway & router.**
> L10: Run one gateway for your models and providers. Connect existing clients through
> L97: - **OpenAI and Anthropic compatibility** — expose Chat Completions, Responses,

## 星数曲线

```mermaid
xychart-beta
    title "bitrouter/bitrouter 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-22", "2026-12-23"]
    y-axis "stars" 238 --> 247
    line [239, 240, 242, 243, 244, 246, 245]
```

2026-11-24 239 → 2026-12-23 245（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `42d5077c5c89` · [字段定义](../../DATASET.md)*
