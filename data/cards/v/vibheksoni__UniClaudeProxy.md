# vibheksoni/UniClaudeProxy

⭐ 64 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vibheksoni/UniClaudeProxy) · 个人维护

**让 Claude Code 接入任意 LLM 后端的 API 转换代理**

基于 FastAPI 的本地代理，将 Anthropic Messages API 请求翻译为 OpenAI 兼容、Google Gemini、DeepSeek、GLM、Ollama 等后端格式，供 Claude Code 直接调用任意模型。支持 SSE 流式、原生函数调用及无原生工具调用模型的 ReAct XML 回退、thinking 块转换、图像三种处理模式、config.json 热重载，默认仅监听 localhost。通过 git clone 源码并 pip 安装依赖运行，模型路由由配置文件按 provider/model 映射完成。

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

- Anthropic Messages API 与 OpenAI/Gemini 协议的双向转换与 SSE 流式回传
- 对无原生函数调用的模型（如本地 Ollama 模型）注入 ReAct XML 工具描述并解析回 tool_use
- config.json 文件监听热重载，无需重启
- 默认 local-only 模式拦截非 localhost 连接

## 适用场景

- 在 Claude Code 中使用 DeepSeek、GLM、Gemini 等模型替代默认后端
- 通过 Ollama 或 LM Studio 让 Claude Code 调用本地模型
- 为不支持原生工具调用的模型补齐 Claude Code 工具调用能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **UniClaudeProxy** is a lightweight, high-performance FastAPI proxy that lets Claude Code talk to **any LLM backend
> L23: Claude Code CLI  -->  UniClaudeProxy (localhost:9223)  -->  Any LLM Provider

## 星数曲线

```mermaid
xychart-beta
    title "vibheksoni/UniClaudeProxy 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-24"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-25 63 → 2026-12-24 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6fa4c5ac5137` · [字段定义](../../DATASET.md)*
