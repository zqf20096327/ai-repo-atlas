# dimaskiddo/rllmx

⭐ 4 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dimaskiddo/rllmx) · 个人维护

**面向 LLM 使用者的多提供商 API 网关：单一端点路由所有模型**

用 Go 编写的 LLM 请求路由网关，是 9Router 的净室重写与即插即用替代：一个端口上提供 OpenAI、Anthropic、Gemini、Responses 四种形状的端点及嵌入、图像、音频接口，支持多账号轮换与冷却、OAuth 令牌刷新、格式互转、有序组合回退、用量与成本统计、断路器与配额跟踪。附带嵌入式管理面板，以单个静态二进制发布，兼容 9router 的 SQLite 数据库并提供迁移命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一端点聚合 OpenAI/Anthropic/Gemini/Responses 形状的请求路由
- 多账号轮换、冷却与指数退避，OAuth 令牌自动刷新
- 9router SQLite 数据库即插即用与 db:import-config 迁移命令
- 单静态二进制含嵌入式面板，支持 Linux/macOS/Windows、amd64/arm64

## 适用场景

- 让 Claude Code、Codex、OpenAI SDK 等客户端不改配置接入多个模型提供商
- 管理同一提供商的多个账号并自动轮换与限流退避
- 跟踪每次请求的 token 用量与成本
- 从 9Router 迁移部署数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Router-LLM** (short name **RLLM**, binary `rllmx`) is an LLM gateway in Go built on the Goravel Lite framework. On
> L9: **Scope:** an LLM request router. No MITM interception, tunnels, installers, launchers or cloud sync.
> L13: * **🔌 One Endpoint:** `/v1/chat/completions`, `/v1/messages`, `/v1/responses`, Gemini `/v1beta` plus `/v1/models`, 

## 星数曲线

```mermaid
xychart-beta
    title "dimaskiddo/rllmx 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c62158f86851` · [字段定义](../../DATASET.md)*
