# patlux/pi-commandcode-provider

⭐ 224 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**pi 编码代理的 Command Code API 接入扩展（18 个模型）**

面向 pi 与 Oh My Pi（OMP）的自定义 provider 扩展包，通过订阅方式接入 Command Code Provider API，提供含 Claude、GPT、DeepSeek、Kimi、GLM、MiniMax、Qwen 在内的 18 个模型。机制包括：从 Provider API 拉取并缓存模型目录、按 supported_endpoints 自动映射 Messages/Responses/Chat Completions 三种接口、/login 浏览器或 API key 认证、配额查询与端点覆盖命令。限制：需要带 Provider API 权限的订阅计划，Go 计划不含 API 访问；非官方社区维护。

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

- 接入 Command Code Provider API，提供 18 个模型（含 Claude/GPT/DeepSeek/GLM/Qwen 等）
- 按模型 supported_endpoints 自动映射 Anthropic Messages / OpenAI Responses / Chat Completions
- 支持 /login 浏览器登录、API key、环境变量与 auth 文件多途径认证
- 提供离线缓存目录、/commandcode-refresh、/commandcode-status 等运行时命令

## 适用场景

- 在 pi 编码代理中使用 Command Code 订阅的多家模型
- 为不同模型指定或恢复特定的推理端点（chat-completions/responses）
- 多扩展共享同一 Command Code 连接与凭据进行推理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L12: This extension requires Provider API access. GOAT, Pro, Max, Team and Provider accounts with API entitlement use th
> L105: The Provider API serves models on different wires, and `/provider/v1/models` advertises the routes each model answ

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 213 --> 225
    line [216, 214, 215, 216, 217, 218, 222, 221, 222, 223, 224, 224]
```

2026-11-22 216 → 2026-12-21 224（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `92380a34eeaa` · [字段定义](../../DATASET.md)*
