# rapidrabbit76/GPTMock

⭐ 35 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/rapidrabbit76/GPTMock) · 个人维护

**用 ChatGPT 账号提供 OpenAI/Ollama 兼容本地 API 代理**

在本地运行一个协议适配层，通过 ChatGPT Codex OAuth 登录获取凭证后，将 OpenAI SDK、OpenAI 兼容前端/网关和 Ollama 兼容客户端的请求转发到 ChatGPT 后端，支持 Responses API、Chat Completions、图像生成与流式输出。适配过程保留模型标识、系统提示词、函数调用 schema、工具选择与推理控制参数；模型目录为配置快照而非实时可用性检查，README 明示后端访问可能在目录更新前变化。提供 Docker 与 uvx（PyPI）两种部署路径，API key 鉴权可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时提供 OpenAI 与 Ollama 兼容端点，支持 Responses API、Chat Completions 与图像生成
- 通过 Codex OAuth 登录复用付费 ChatGPT 账号访问后端
- 适配保留系统消息、strict 函数 schema、工具选择与 reasoning 控制参数
- docker-compose.local.yml 提供 UID 10001、只读根文件系统、drop capabilities 等加固运行配置

## 适用场景

- 让 OpenAI SDK 客户端走 ChatGPT 账号而不直接用 API key
- 让 Ollama 兼容客户端接入 ChatGPT 后端模型
- 为 OpenCode 等 agent 前端配置本地推理端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: GPTMock runs a local protocol adapter in front of the ChatGPT Codex backend. OpenAI SDKs, OpenAI-compatible fronten
> L19: GPTMock adapts client requests to the backend's supported format while preserving model identity, instruction text,

## 星数曲线

```mermaid
xychart-beta
    title "rapidrabbit76/GPTMock 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-26", "2026-12-28"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-17 34 → 2026-12-28 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9e072af7f895` · [字段定义](../../DATASET.md)*
