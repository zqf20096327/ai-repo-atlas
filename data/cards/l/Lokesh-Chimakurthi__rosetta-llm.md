# Lokesh-Chimakurthi/rosetta-llm

⭐ 13 · Python · 推送 2026-12-22 · [GitHub](https://github.com/Lokesh-Chimakurthi/rosetta-llm) · [官网](https://pypi.org/project/rosetta-llm/) · 个人维护

**LLM API 多格式互转代理：让任意客户端 SDK 接任意提供方**

以代理形式运行的 LLM API 翻译网关：在 OpenAI Chat Completions、OpenAI Responses 与 Anthropic Messages 三种格式之间做双向转换，使客户端无需匹配提供方原生 API 即可调用。配置读取单个 TOML 文件，支持按 provider/model 两级表配置连接、超时、密钥、请求参数填充/覆盖/删除与模型能力声明；提供 /v1/models 列表与流式 keepalive。安全机制包括：默认仅绑定 127.0.0.1，非回环地址未配置密钥则拒绝启动，密钥不进日志。安装途径含 uvx、uv tool、Docker 与源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 API 格式（OpenAI Chat/OpenAI Responses/Anthropic Messages）双向翻译
- TOML 单文件配置，支持未知键校验、request_defaults/overrides/drop_params 参数控制
- 模型能力声明（thinking/effort/sampling 等）避免翻译后请求被上游 400 拒绝
- 安全启动检查：非回环绑定需密钥，`rosetta-llm check` 可离线校验配置

## 适用场景

- 让仅支持 OpenAI SDK 的客户端调用 Anthropic 格式的提供方
- 为 Claude Code 搭建带模型选择器的 LLM 网关
- 统一管理多个上游提供方的密钥、超时与请求参数

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Multi-format bidirectional translation proxy for LLM APIs. Translates between OpenAI Chat Completions, OpenAI Respon
> L124: |`[providers.<key>] format`|required|`openai_chat`, `openai_responses` or `anthropic`|
> L145: - A provider key matches `^[A-Za-z0-9_.-]+$`; `claude-code` is reserved. A `[models]` key is `<existing provider>/

## 星数曲线

```mermaid
xychart-beta
    title "Lokesh-Chimakurthi/rosetta-llm 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `07f495f901da` · [字段定义](../../DATASET.md)*
