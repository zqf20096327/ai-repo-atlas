# lidge-jun/opencodex

⭐ 19,262 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lidge-jun/opencodex) · [官网](https://opencodex.me/) · 个人维护

**本地网关代理：让编程工具接入任意 LLM 提供商**

运行在本地的轻量网关，接收 Responses、Chat Completions 与 Anthropic Messages 三种 API，将请求翻译为各提供商的协议，转发流式输出、工具调用、推理与图像。通过 npm 安装 CLI（需 Node 18+，Bun 运行时随安装捆绑）或下载桌面应用，默认在 localhost:10100 提供 Web 仪表盘管理提供商、模型与账号，内置 40+ 提供商并支持任意 OpenAI 兼容端点；支持跨提供商故障转移/加权轮询的 Combo、子代理路由、xAI/Anthropic/Kimi 的 OAuth 登录，缓存与缓冲设有内存上限（默认 256 MiB 预算）。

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

- 在本地翻译三种 API 协议，为 Codex、Claude Code、Claude Desktop、Grok Build 等工具路由任意模型
- 内置 40+ 提供商，支持任意 OpenAI 兼容端点
- Combo 虚拟模型支持跨提供商故障转移或加权轮询
- 仪表盘实时展示请求日志与缓存 token 计数，内存占用设有上限

## 适用场景

- 在 Codex CLI 里通过 provider/model 语法切换到 Anthropic、Gemini 或本地 Ollama 模型
- 用统一网关管理多个提供商账号与 API key，避免逐工具配置
- 为非 OpenAI 模型补充联网搜索与图像理解 sidecar
- 以桌面应用或后台服务形式常驻本地代理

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
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18786 --> 19305
    line [18829, 18855, 18868, 18879, 18891, 18893, 18913, 18959, 18988, 19012, 19024, 19040, 19071, 19085, 19117, 19133, 19144, 19154, 19163, 19179, 19193, 19206, 19214, 19219, 19225, 19253, 19262]
```

2026-12-02 18,829 → 2026-12-31 19,262（+433）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4a91ad69a50b` · [字段定义](../../DATASET.md)*
