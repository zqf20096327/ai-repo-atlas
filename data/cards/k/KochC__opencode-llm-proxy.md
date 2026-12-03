# KochC/opencode-llm-proxy

⭐ 93 · JavaScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/KochC/opencode-llm-proxy) · [官网](https://www.npmjs.com/package/opencode-llm-proxy) · 个人维护

**本地 LLM 网关插件：让多种 API 格式的工具复用 OpenCode 已配置的模型**

以 OpenCode 插件形式运行，启动本地 HTTP 服务器（默认 127.0.0.1:4010），在调用方使用的 API 格式与 OpenCode 已配置的 LLM 提供方之间做格式转换，支持四种 API 格式（OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、Gemini），均支持流式与工具/函数调用（含并行工具调用）。通过 npm 安装或下载单文件加载，非独立服务器，必须经 OpenCode 加载启动；提供令牌认证、CORS、并发与超时、Prometheus 指标等环境变量配置。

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

- 四种 API 格式端点（OpenAI/Responses/Anthropic/Gemini），支持流式与并行工具调用
- 格式互译：工具无需改代码即可切换底层模型
- 模型别名与回退列表、令牌认证、CORS 与局域网暴露配置
- 可选 Prometheus 指标端点与多模态输入（图像/文档/文件，data URL 内嵌）

## 适用场景

- 让只接受 OpenAI 兼容 URL 的工具使用 GitHub Copilot 订阅的模型
- 本地 Ollama 模型通过 OpenAI SDK 直接调用
- 在 OpenCode 配置中统一切换模型而无需改动应用代码
- 局域网内团队成员共享已认证的模型访问

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: opencode-llm-proxy is an OpenCode plugin that starts a local HTTP server on `http://127.0.0.1:4010`. It translates 
> L65: Most LLM tools speak exactly one API dialect. OpenCode already manages connections to every provider you use. This 
> L99: This package is an OpenCode plugin, not a standalone server. It intentionally has no `npm start` command; load it t

## 星数曲线

```mermaid
xychart-beta
    title "KochC/opencode-llm-proxy 星数(近 14 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-03"]
    y-axis "stars" 77 --> 94
    line [83, 84, 85, 78, 86, 88, 89, 91, 90, 91, 92, 91, 92, 93]
```

2026-10-31 83 → 2026-12-03 93（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `08bce068f80d` · [字段定义](../../DATASET.md)*
