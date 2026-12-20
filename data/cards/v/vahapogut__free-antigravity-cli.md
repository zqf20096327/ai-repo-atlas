# vahapogut/free-antigravity-cli

⭐ 30 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/vahapogut/free-antigravity-cli) · [官网](https://www.npmjs.com/package/free-antigravity-cli) · 个人维护

**包装官方 Antigravity CLI，接入自定义模型提供商**

该工具是官方 Antigravity CLI（agy）的薄包装：启动本地代理（127.0.0.1:50998）拦截 fetchAvailableModels 调用，注入用户自定义模型定义，并通过同长度二进制补丁将 agy 的 Cloud Code 端点重定向到代理，随后移交原生 agy CLI。支持 Gemini 格式与 OpenAI/Anthropic/Ollama 等格式间的翻译与流式转换。需 Node.js ≥18、已安装官方 agy 且先登录 Antigravity 桌面端；提供 antigravity restore 恢复原二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地代理拦截模型列表并注入自定义模型定义
- 同长度二进制补丁重定向端点，带备份与恢复命令
- 支持 Gemini↔OpenAI/Anthropic/Ollama 格式与流式翻译
- agent-models.json 可选地将子代理请求路由到自定义模型

## 适用场景

- 在原生 agy CLI 中使用 OpenAI/Anthropic 等自定义模型
- 本地 Ollama/llama.cpp/LM Studio 模型接入 agy
- 将 agy 子代理请求路由到指定外部模型以节省 Gemini 配额

## 场景标签

 · 领域:LLM 基础设施/工具链

## 证据(README 行号)

> L7: **Open Source Community Edition** — Wraps the official Antigravity CLI (`agy`) with custom AI model support.
> L30: The CLI is a thin wrapper: it starts a local HTTP proxy that intercepts `fetchAvailableModels` API calls, injects y

## 星数曲线

```mermaid
xychart-beta
    title "vahapogut/free-antigravity-cli 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 14 --> 31
    line [15, 16, 17, 18, 20, 21, 22, 23, 24, 26, 27, 28, 29, 30, 30]
```

2026-11-21 15 → 2026-12-20 30（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `77b4c35e2114` · [字段定义](../../DATASET.md)*
