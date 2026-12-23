# lidge-jun/opencodex

⭐ 19,179 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lidge-jun/opencodex) · [官网](https://opencodex.me/) · 个人维护

**本地 AI 网关：让 Codex/Claude Code 等编码工具使用任意模型**

opencodex 是一个本地代理网关，位于编码工具与模型提供商之间：接受 Responses、Chat Completions 和 Anthropic Messages 三种 API，把请求翻译为各提供商的协议，并透传流式、工具调用、推理与图像内容。通过 npm 安装 CLI 或下载桌面安装包运行，在 localhost:10100 提供代理与 Web 仪表盘；支持 provider/model 路由语法、Combo 故障转移/加权轮询、子代理路由、xAI/Anthropic/Kimi 的 OAuth 登录，以及内存上限管理。支持 macOS/Linux/Windows，CLI 需 Node 18+。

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

- 接受 Responses/Chat Completions/Anthropic Messages API 并翻译为各提供商协议，透传流式、工具调用、推理与图像
- 40+ 内置提供商与任意 OpenAI 兼容端点，provider/model 路由语法与 Combo 故障转移/加权轮询
- OAuth 登录（xAI/Anthropic/Kimi）、web 搜索与视觉 sidecar、实时请求日志仪表盘
- 提供 macOS/Windows/Linux 桌面安装包，CLI 需 Node 18+，Bun 运行时随 npm 安装打包

## 适用场景

- 让 Codex CLI 或 Claude Code 改用 Claude/Gemini/Ollama 等模型而保留原生界面
- 在多个提供商间做故障转移或加权轮询的虚拟模型
- 本地仪表盘查看请求日志、OAuth 状态与用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L50: opencodex is a lightweight local gateway between your coding tools and your model providers. It
> L129: - **Use any LLM with Codex, Claude Code, Claude Desktop, and Grok Build** — 40+ providers out of

## 星数曲线

```mermaid
xychart-beta
    title "lidge-jun/opencodex 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 18662 --> 19226
    line [18709, 18728, 18750, 18765, 18775, 18776, 18790, 18829, 18855, 18868, 18879, 18891, 18893, 18913, 18959, 18988, 19012, 19024, 19040, 19071, 19085, 19117, 19133, 19144, 19154, 19163, 19179]
```

2026-11-24 18,709 → 2026-12-23 19,179（+470）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d978285dfb5b` · [字段定义](../../DATASET.md)*
