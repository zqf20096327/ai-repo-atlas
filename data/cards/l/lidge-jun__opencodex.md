# lidge-jun/opencodex

⭐ 18,893 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/lidge-jun/opencodex) · [官网](https://opencodex.me/) · 个人维护

**本地 LLM 网关：让 Codex/Claude Code 等编码工具使用任意模型**

opencodex 是运行在本地的代理网关，接收 Responses、Chat Completions 和 Anthropic Messages API 请求并翻译为各家提供商的协议，携带流式、工具调用、推理与图像内容。通过 Web 仪表盘（localhost:10100）配置 40+ 内置提供商或任意 OpenAI 兼容端点，支持 provider/model 路由语法、跨提供商的 failover/加权轮询 Combo、子代理模型、xAI/Anthropic/Kimi 的 OAuth 登录，以及非 OpenAI 模型的网页搜索与视觉 sidecar。CLI 经 npm 安装需 Node 18+；桌面应用（beta）提供 macOS/Windows/Linux 安装包，无需 Node 或 Bun。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 100,224 位贡献者
- 涨星:近 1 天 **+59**(自 20261016 起算)
- 安装:npm 包 `@bitkyc08/opencodex` 月下载 97,261
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 接受 Responses/Chat Completions/Anthropic Messages 三种 API 并做协议翻译
- 40+ 内置提供商及任意 OpenAI 兼容端点，provider/model 路由语法
- Combo 提供 failover 与加权轮询，子代理可选用路由模型
- 提供 live 请求日志仪表盘、/healthz 与 /readyz 健康端点

## 适用场景

- 让 Claude Code/Codex 等工具使用非官方默认的模型
- 本地集中管理多家模型提供商的账户与密钥
- 跨提供商配置故障转移与负载分配的虚拟模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L50: opencodex is a lightweight local gateway between your coding tools and your model providers. It
> L51: accepts the Responses, Chat Completions and Anthropic Messages APIs and translates each request into
> L129: - **Use any LLM with Codex, Claude Code, Claude Desktop, and Grok Build** — 40+ providers out of

## 星数曲线

```mermaid
xychart-beta
    title "lidge-jun/opencodex 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 17738 --> 18998
    line [17843, 18298, 18359, 18399, 18441, 18487, 18532, 18575, 18599, 18613, 18637, 18666, 18685, 18697, 18709, 18728, 18750, 18765, 18775, 18776, 18790, 18829, 18855, 18868, 18879, 18891, 18893]
```

2026-11-07 17,843 → 2026-12-07 18,893（+1,050）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3a20226fbe83` · [字段定义](../../DATASET.md)*
