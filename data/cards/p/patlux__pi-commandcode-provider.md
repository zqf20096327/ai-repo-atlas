# patlux/pi-commandcode-provider

⭐ 223 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**pi/OMP 的 Command Code API 自定义模型 provider 扩展**

为 pi 编码代理及 Oh My Pi（OMP）提供接入 Command Code Provider API 的自定义 provider 包，覆盖 Claude、GPT、DeepSeek、Kimi、GLM、MiniMax、Qwen 等 18 个模型。机制包括：浏览器登录或 API key 认证、按 supported_endpoints 字段自动路由到 Anthropic Messages/OpenAI Responses/Chat Completions 三种 wire、模型目录缓存与后台刷新、持久化端点覆盖与诊断命令。要求账户具备 Provider API 访问权限，Go 计划不包含 API 访问；社区维护，非官方集成。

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

- 接入 Command Code Provider API 的 18 个模型（Claude/GPT/DeepSeek/Kimi/GLM/MiniMax/Qwen 等）
- 按模型自动路由 Anthropic Messages / Responses / Chat Completions 三种 wire，支持持久化端点覆盖
- 模型目录缓存与后台刷新，离线时沿用上次有效目录
- 提供 /commandcode-status、/commandcode-diagnostics、/commandcode-refresh 等运行时命令

## 适用场景

- 在 pi 或 Oh My Pi 中通过订阅接入 Command Code 的多模型推理
- 为不同模型指定或恢复特定的 API wire 路由
- 诊断模型端点、配额与请求传输状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L22: ## Install
> L105: The Provider API serves models on different wires, and `/provider/v1/models` advertises the routes each model answ

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 213 --> 224
    line [217, 216, 214, 215, 216, 217, 218, 222, 221, 222, 223]
```

2026-11-18 217 → 2026-12-17 223（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ff67e9423d68` · [字段定义](../../DATASET.md)*
