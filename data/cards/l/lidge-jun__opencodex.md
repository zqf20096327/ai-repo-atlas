# lidge-jun/opencodex

⭐ 19,253 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lidge-jun/opencodex) · [官网](https://opencodex.me/) · 个人维护

**本地网关：让 Codex/Claude Code 等工具使用任意 LLM 提供方**

运行在本地（默认 localhost:10100）的轻量网关与 Web 控制台，接受 Responses、Chat Completions、Anthropic Messages 三种 API，将请求转换为各提供方的协议，并在支持范围内传递流式、工具调用、推理与图像。内置 40+ 提供方，支持 provider/model 路由语法、多提供方故障转移/加权轮询的 Combo、子代理模型选择、xAI/Anthropic/Kimi 的 OAuth 登录，以及 Web 搜索与视觉 sidecar。CLI 需 Node 18+，桌面应用无需 Node/Bun；`ocx stop` 可恢复原始配置。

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

- 内置 40+ 提供方及任意 OpenAI 兼容端点接入
- provider/model 路由语法与 Combo 故障转移/加权轮询
- OAuth 免 API key（xAI/Anthropic/Kimi）与 Web 搜索/视觉 sidecar
- Web 控制台含实时请求日志，缓存存储均有字节上限

## 适用场景

- 让 Codex CLI 或 Claude Code 走自选的模型提供方
- 多个编码工具统一经一个本地代理管理模型与账号
- 无 API key 场景下用 OAuth 登录接入模型

## 场景标签

`模型网关` `编码 Agent` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L50: opencodex is a lightweight local gateway between your coding tools and your model providers. It
> L129: - **Use any LLM with Codex, Claude Code, Claude Desktop, and Grok Build** — 40+ providers out of

## 星数曲线

```mermaid
xychart-beta
    title "lidge-jun/opencodex 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 18744 --> 19299
    line [18790, 18829, 18855, 18868, 18879, 18891, 18893, 18913, 18959, 18988, 19012, 19024, 19040, 19071, 19085, 19117, 19133, 19144, 19154, 19163, 19179, 19193, 19206, 19214, 19219, 19225, 19253]
```

2026-12-01 18,790 → 2026-12-30 19,253（+463）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fffec64e8bda` · [字段定义](../../DATASET.md)*
