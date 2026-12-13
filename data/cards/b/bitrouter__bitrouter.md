# bitrouter/bitrouter

⭐ 244 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/bitrouter/bitrouter) · [官网](https://bitrouter.ai) · 组织维护

**兼容 OpenAI/Anthropic 协议的推理网关与路由器**

以单一网关统一接入多个模型与提供商：客户端通过 OpenAI Chat Completions、Responses 或 Anthropic Messages 协议连接，支持跨协议路由、提供商优先级排序与可重试故障回退，路由策略保存在用户自有文件中并需显式发布生效。以 Rust 编写的独立 CLI/服务形式分发，提供 GitHub Releases 安装包，默认监听 127.0.0.1:4356；另含可选的 BRO 本地 harness 与 Agent Skill 辅助安装。托管凭据获取与账号管理不在 OSS 可执行文件内提供。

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

- 一个网关同时暴露 OpenAI Chat Completions/Responses 与 Anthropic Messages 端点
- 跨协议路由与提供商优先级回退
- 路由策略文件可审查 diff、显式发布生效
- 提供 /bitrouter Agent Skill 供编码代理辅助安装配置

## 适用场景

- 统一接入多个模型提供商并按优先级自动回退
- 让现有 OpenAI/Anthropic SDK 客户端不改代码切换后端
- 用策略文件集中管理 agent 请求的模型选择

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **OpenAI- and Anthropic-compatible inference gateway & router.**
> L10: Run one gateway for your models and providers. Connect existing clients through
> L12: routing, provider fallback, and inspectable routing policies.

## 星数曲线

```mermaid
xychart-beta
    title "bitrouter/bitrouter 星数(近 6 点)"
    x-axis ["2026-11-14", "2026-11-25", "2026-11-27", "2026-12-04", "2026-12-09", "2026-12-13"]
    y-axis "stars" 238 --> 245
    line [239, 240, 242, 243, 244, 244]
```

2026-11-14 239 → 2026-12-13 244（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2e9962ad8253` · [字段定义](../../DATASET.md)*
