# logicplanes/kaeso

⭐ 66 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/logicplanes/kaeso) · [官网](https://kaeso.app) · 个人维护 · 中文 README

**自托管 AI 网关：一套 API 统一接入各家模型服务商**

用 Rust 编写的自托管 AI 网关，MIT 许可、无付费版。对外提供 OpenAI、Anthropic、Gemini、ElevenLabs 兼容 API，将请求转发并翻译到内置的数十个服务商或自定义模型服务器，覆盖聊天、嵌入、重排、图像、语音、转录等。内置 SSO（OIDC/SAML）、SCIM、角色、预算与限流、guardrails、别名路由、key 池、请求日志、playground、MCP portal，以及提示词版本管理、数据集与评测。安装方式为安装脚本+Docker Compose 或 Kubernetes Helm chart。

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

- OpenAI/Anthropic/Gemini/ElevenLabs 兼容 API 与格式翻译
- 硬预算、限流、别名路由、fallback、key 池与响应缓存
- SSO（OIDC/SAML）、SCIM 2.0、角色与审计日志
- MCP portal 与提示词/数据集/评测功能

## 适用场景

- 为团队统一管理多家模型服务商的 API key 与用量预算
- 在不改代码的情况下切换或回退模型
- 通过网关给 claude.ai/ChatGPT 等 MCP 客户端接入自有 MCP 服务器
- 对编码工具（Claude Code 等）的模型调用做统一计费与日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source AI gateway you run yourself
> L8:  One OpenAI-, Anthropic-, Gemini- and ElevenLabs-compatible API in front of every provider and your own model server
> L160: The gateway is one Rust process with no garbage collector between your app and the provider. Run several behind Ca

## 星数曲线

```mermaid
xychart-beta
    title "logicplanes/kaeso 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 16 --> 70
    line [20, 62, 65, 66, 66]
```

2026-11-25 20 → 2026-12-06 66（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `166343c66424` · [字段定义](../../DATASET.md)*
