# hotchpotch/openai-api-server-via-codex

⭐ 108 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/hotchpotch/openai-api-server-via-codex) · [官网]( ) · 个人维护

**把 ChatGPT 订阅的 Codex 暴露为 OpenAI 兼容 API 的 Go 代理服务器**

非官方 Go 编写的轻量服务器：读取 ChatGPT 登录的 Codex 凭据（~/.codex/auth.json），在本地回环端口暴露 OpenAI 兼容的 Responses 与 Chat Completions API，支持流式、tools、结构化输出、图像输入与音频转录，使现有 OpenAI SDK 与自定义 base URL 客户端可直接调用。订阅额度内无按 token 计费，但计划限额仍生效；凭据文件变更可热加载，401 自动重试一次，支持 --api-key 保护入站请求与日志脱敏。提供 uvx、独立二进制、Docker、go install 多种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 Go 服务器，暴露 Responses 与 Chat Completions 兼容端点，支持流式/tools/结构化输出/图像/音频转录
- 复用 ChatGPT 订阅的 Codex 额度，无需 Platform API key
- 多种安装途径：uvx wheels、GitHub Release 二进制、GHCR Docker 镜像、go install、源码构建
- 本地安全默认：回环绑定、凭据日志脱敏、可选 --api-key 入站鉴权

## 适用场景

- 在脚本和本地工具中用 ChatGPT 订阅替代按 token 计费的 Platform API
- 复用为 openai-python/LangChain/LiteLLM 编写的现有客户端代码
- 给无法直连 Codex 后端的工具提供一个一致的本地 API

## 场景标签

 · 领域:LLM 基础设施/API 代理

## 证据(README 行号)

> L11: much like the OpenAI API. This unofficial server exposes it as an
> L18: Start the Go server with uvx, then call the OpenAI-compatible Responses API
> L102: |OpenAI compatibility|Responses, Chat Completions, streaming, tools, structured output, images, and audio transcri

## 星数曲线

```mermaid
xychart-beta
    title "hotchpotch/openai-api-server-via-codex 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 97 --> 109
    line [98, 99, 100, 101, 103, 104, 106, 107, 108, 108]
```

2026-12-03 98 → 2027-01-02 108（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d696a13c0de5` · [字段定义](../../DATASET.md)*
