# vibheksoni/UniClaudeProxy

⭐ 64 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vibheksoni/UniClaudeProxy) · 个人维护

**让 Claude Code 接任意 LLM 的 Anthropic API 代理**

基于 FastAPI 的本地代理，将 Claude Code 发出的 Anthropic Messages API 请求翻译为 OpenAI 兼容、Gemini 或 Anthropic 直通格式并回传 Anthropic SSE 事件。支持全量工具调用（含对无原生 function calling 模型的 ReAct XML 回退）、思考块转换、图片三模式处理、config.json 热重载与每提供商自定义请求头。默认 local_only 模式仅接受 localhost 连接。通过 pip 装依赖、uvicorn 运行，配置模型映射后将 Claude Code 的 API URL 指向本代理即可。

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

- Anthropic API 到 OpenAI 兼容/Gemini/Anthropic 直通的双向协议翻译与 SSE 流式输出
- 全提供商工具调用，含 ReAct XML 回退（注入 XML 工具描述并解析 tool_call 输出）
- config.json 文件监听热重载，无需重启
- 默认 local_only 模式拒绝非 localhost 连接

## 适用场景

- 在 Claude Code 里使用 DeepSeek、GLM、Gemini 或本地 Ollama 模型
- 为不支持原生 function calling 的本地模型启用工具调用
- 按模型替换系统提示词中导致拒答的身份声明

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **UniClaudeProxy** is a FastAPI proxy that lets Claude Code talk to **any LLM backend** — OpenAI-compatible APIs, G
> L21: Claude Code CLI  -->  UniClaudeProxy (localhost:9223)  -->  Any LLM Provider

## 星数曲线

```mermaid
xychart-beta
    title "vibheksoni/UniClaudeProxy 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-27"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-11-28 63 → 2026-12-27 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bdae3061ea38` · [字段定义](../../DATASET.md)*
