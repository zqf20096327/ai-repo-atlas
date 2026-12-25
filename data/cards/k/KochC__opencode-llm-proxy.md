# KochC/opencode-llm-proxy

⭐ 99 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/KochC/opencode-llm-proxy) · [官网](https://www.npmjs.com/package/opencode-llm-proxy) · 个人维护

**本地 LLM 网关插件：让任意 API 格式的工具复用 OpenCode 已配置的模型**

OpenCode 插件，启动本地 HTTP 服务（默认 127.0.0.1:4010），在工具所讲的 API 方言（OpenAI Chat Completions/Responses、Anthropic Messages、Gemini）与 OpenCode 已配置的 LLM 提供方之间做格式转换，支持流式输出与并行 tool/function calling。附 Web 仪表盘（Playground、请求检查与重放、模型别名、诊断）与 TUI 命令。依赖 OpenCode 运行，无独立 npm start 入口；需 Node/npm 环境，通过插件方式加载。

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

- 支持四种 API 格式端点，全部含流式与 tool/function calling（含并行工具调用）
- 内置自包含 Web 仪表盘：Playground、请求检查/重放、别名与诊断
- 统一 JSON 配置文件支持热重载、环境变量优先级与 token 轮换
- 面向 n8n/LangChain/Continue/Zed 等客户端的对接配方

## 适用场景

- 让只接受 OpenAI 兼容 URL 的工具（Open WebUI、Chatbox 等）用上 GitHub Copilot 订阅里的模型
- 本地 Ollama 模型直接以 OpenAI SDK base_url 方式调用
- 不改动代码即可统一切换各工具使用的模型
- 为需要真实工具调用的 coding agent 提供代理端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: opencode-llm-proxy is an OpenCode plugin that starts a local HTTP server on `http://127.0.0.1:4010`. It translates 
> L65: Most LLM tools speak exactly one API dialect. OpenCode already manages connections to every provider you use. This 

## 星数曲线

```mermaid
xychart-beta
    title "KochC/opencode-llm-proxy 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 90 --> 100
    line [92, 91, 92, 93, 95, 96, 97, 98, 97, 99, 99]
```

2026-11-26 92 → 2026-12-25 99（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d491d6b6f4a8` · [字段定义](../../DATASET.md)*
