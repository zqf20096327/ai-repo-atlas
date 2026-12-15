# joutvhu/mapigate

⭐ 9 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/joutvhu/mapigate) · [官网](https://www.npmjs.com/package/mapigate) · 个人维护

**面向 AI 编程助手的本地模型网关与 Token 优化器**

运行在本机的本地 API 网关（Node.js，端口 20128），同时提供 OpenAI、Anthropic、Responses 三种客户端 API 协议，内置 152+ provider 模块（32 个运行时 + 119 个目录型），为 Claude Code、Cursor、Cline 等 26 个编程工具提供统一接入。核心机制包括多账号轮换与 429 自动回退的 Combo 路由引擎、压缩 git diff/终端日志以节省 20–40% 输入 token 的 Token Saver（fail-open、错误输出不压缩），以及将硬编码端点的工具流量重定向的 MITM 代理。支持 Web 仪表盘、CLI、TUI、系统托盘与开机自启，本地运行无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地端口提供 OpenAI/Anthropic/Responses 三种协议并跨协议翻译
- 152+ 内置 provider，支持多账号轮换、fallback/round-robin/fusion 等 5 种 combo 策略
- Token Saver 就地压缩工具输出（宣称节省 20–40% 输入 token），错误输出不压缩
- MITM 代理可为硬编码端点的工具重定向流量；密钥以 AES-256-GCM 加密存储

## 适用场景

- 让多个编程工具通过统一网关接入不同模型提供商和账号
- 一个账号触发限流时自动回退到备用账号或备用模型
- 压缩 agent 往返中的 git diff 与终端日志以减少 token 消耗
- 集中管理各编程工具的 API key、OAuth 登录与模型映射

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### Local-first AI model gateway and token optimizer for coding assistants
> L18: Mapigate is a local API gateway that runs on your machine (Node.js, single port `20128`). Coding tools send request
> L25: |**Providers**|152+ built in: 32 runtime (OAuth / custom auth: Claude, OpenAI, Gemini, Copilot, Codex, Kiro, Cursor

## 星数曲线

```mermaid
xychart-beta
    title "joutvhu/mapigate 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-15"]
    y-axis "stars" 3 --> 10
    line [4, 5, 8, 9, 9]
```

2026-11-29 4 → 2026-12-15 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d1d903aa4987` · [字段定义](../../DATASET.md)*
