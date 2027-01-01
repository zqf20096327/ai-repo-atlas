# patlux/pi-commandcode-provider

⭐ 223 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/patlux/pi-commandcode-provider) · [官网](https://pi.dev/packages/pi-commandcode-provider) · 个人维护

**为 pi 接入 Command Code API 的自定义 provider 扩展**

pi 的社区维护自定义 provider 包（非官方），将 Command Code Provider API 接入 pi 与 Oh My Pi 主机。机制包括：浏览器登录或 API key 认证、从 Provider API 拉取模型目录并缓存（离线时用缓存目录启动）、按模型 supported_endpoints 自动选择 Anthropic Messages / OpenAI Responses / Chat Completions 三种协议线路、提供 /commandcode-endpoint、/commandcode-status 等管理命令。限制：需要带 Provider API 权限的 Command Code 套餐（Go 套餐无 API 权限），模型可用性取决于账户套餐。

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

- 接入 pi 与 Oh My Pi（omp plugin install）双主机
- 按模型自动路由三种协议线路，支持持久化 endpoint 覆盖
- 模型目录缓存与离线启动、后台刷新机制
- 支持环境变量与多路径 auth 文件读取凭证

## 适用场景

- 在 pi 中通过 Command Code 订阅使用 Claude、DeepSeek 等 18 个模型
- 为同一主机上共享凭证的扩展（后台 agent、memory worker）复用连接
- 需要按模型固定或切换 endpoint 线路的场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A custom provider for pi that connects to the Command Code Provider API.
> L22: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "patlux/pi-commandcode-provider 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 215 --> 225
    line [216, 217, 218, 222, 221, 222, 223, 224, 223, 224, 223, 223]
```

2026-12-03 216 → 2027-01-01 223（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7189fa058824` · [字段定义](../../DATASET.md)*
