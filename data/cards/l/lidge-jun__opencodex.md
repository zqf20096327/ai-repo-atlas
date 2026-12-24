# lidge-jun/opencodex

⭐ 19,206 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lidge-jun/opencodex) · [官网](https://opencodex.me/) · 个人维护 · 中文 README

**本地网关代理：让编码工具使用任意 LLM 提供商**

opencodex 是一个本地网关，介于编码工具（Codex、Claude Code、Claude Desktop、Grok Build 等）与模型提供商之间；接受 Responses、Chat Completions 与 Anthropic Messages API 并翻译为提供商协议，支持流式、工具调用、推理与图像。内置 40+ 提供商配置，提供 Web 仪表盘（localhost:10100）、provider/model 路由、Combo 故障转移/加权轮询、子代理路由、OAuth 免 API key 登录。npm 安装（Node 18+，Bun 运行时捆绑），另有 macOS/Windows/Linux 桌面包。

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

- 接受三种 API 协议并翻译为各提供商的协议格式
- 40+ 内置提供商及任意 OpenAI 兼容端点
- provider/model 路由语法与 Combo 故障转移/加权轮询
- Web 仪表盘实时请求日志与内存预算管理

## 适用场景

- 让 Codex CLI 路由到非 OpenAI 的模型
- 在 Claude Code/Claude Desktop 中切换多个提供商模型
- 本地网络内统一管理多个 AI 编码工具的模型接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L50: opencodex is a lightweight local gateway between your coding tools and your model providers. It
> L53: model and provider support them. Use Claude, Gemini, Grok, GLM, DeepSeek, Kimi, Qwen, Ollama and other
> L206: OpenAI (ChatGPT login or API key), Anthropic, Google Gemini, xAI, Kimi, Azure OpenAI, Ollama

## 星数曲线

```mermaid
xychart-beta
    title "lidge-jun/opencodex 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18682 --> 19239
    line [18728, 18750, 18765, 18775, 18776, 18790, 18829, 18855, 18868, 18879, 18891, 18893, 18913, 18959, 18988, 19012, 19024, 19040, 19071, 19085, 19117, 19133, 19144, 19154, 19163, 19179, 19193]
```

2026-11-25 18,728 → 2026-12-24 19,193（+465）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `104c1e7a0f68` · [字段定义](../../DATASET.md)*
