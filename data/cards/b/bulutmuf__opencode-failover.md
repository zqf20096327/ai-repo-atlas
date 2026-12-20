# bulutmuf/opencode-failover

⭐ 54 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bulutmuf/opencode-failover) · [官网](https://www.npmjs.com/package/opencode-failover) · 个人维护

**OpenCode 插件：多 API key 自动轮换与限流故障转移**

面向 OpenCode 用户的 API key 管理插件。为每个 provider 配置多个 key，按加权轮询分发请求；遇 429 限流时将 key 隔离（60-300 秒指数退避）并切换到下一可用 key，401/权限错误则永久禁用，5xx 临时隔离。提供 LLM 自然语言工具（keychain-setup/remove/status/reset）与 TUI 面板查看 key 状态。基于 OpenCode V2 插件 API 与 session hooks 实现；V1 用户需使用 2.0.7 版本线。通过 npm 或 OpenCode CLI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加权轮询 key 轮换，429 时指数退避隔离（60s-300s 上限）
- 错误分类处理：401/403 永久禁用，402/5xx 自动恢复
- LLM 自然语言工具与 /keychain TUI 面板实时监控 key 状态
- 支持 NVIDIA NIM、OpenRouter、Anthropic、OpenAI 及任意 OpenCode 兼容 provider

## 适用场景

- 为单个 LLM provider 配置多个 API key 避免限流中断
- 团队多账号 key 池化管理与状态监控
- 本地开发 OpenCode 插件时调试请求注入流程

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenCode plugin for automatic API-key failover and rotation across multiple provider keys.
> L19: **opencode-failover** is a OpenCode plugin that automatically rotates API keys across multiple provider credentials
> L25: - Built on the native OpenCode V2 plugin API and session hooks

## 星数曲线

```mermaid
xychart-beta
    title "bulutmuf/opencode-failover 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-19", "2026-12-20"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-11-21 52 → 2026-12-20 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f5f479c7c2cd` · [字段定义](../../DATASET.md)*
