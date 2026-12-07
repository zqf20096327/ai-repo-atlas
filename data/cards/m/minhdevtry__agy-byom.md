# minhdevtry/agy-byom

⭐ 141 · Go · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/minhdevtry/agy-byom) · 个人维护

**让 Google Antigravity 使用自定义 OpenAI/Anthropic 兼容模型的本地网关**

本地回环网关与 Antigravity sidecar 插件：将 Antigravity 的 Gemini 线格式翻译为 Anthropic Messages、OpenAI Chat Completions 及 Responses API，使自带 API key 的模型、本地 LLM 服务器与 ChatGPT 订阅账号出现在官方模型选择器中，Orchestrator 与 Executor 槽位可与原生模型混用。不修改 Antigravity 二进制，凭据存于本地 0600 文件，流量仅走 127.0.0.1:24180，支持多账号轮换、429 冷却、用量统计与只读 MCP 遥测。提供 Linux/macOS/Windows 安装脚本与 Go 源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini 线格式到 Anthropic/OpenAI 协议的本地翻译网关
- 多账号 ChatGPT 订阅池：Fill-First/Round-Robin 轮换、429 自动冷却、实时配额条
- 自动检测本地 Ollama、LM Studio、vLLM、llama.cpp 服务器并测试工具调用
- BYOM Studio 四标签 sidecar 插件，展示每提供商请求数、缓存命中率与延迟

## 适用场景

- 用自己的 API key 或本地模型驱动 Antigravity 的 Orchestrator/Executor
- 管理多个 ChatGPT 订阅账号的轮换与配额
- 在无需改二进制的前提下给免费档 Antigravity 增加 Orchestrator 模型入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: A local gateway and Antigravity sidecar plugin by minhdevtry that lets you run your own API keys, local LLMs (Ollam
> L33: - Translates Antigravity's Gemini wire format to Anthropic Messages (`/v1/messages` with sliding prompt-cache break
> L127: |`agy-byom serve`|Run the local loopback gateway (`127.0.0.1:24180`)|

## 星数曲线

```mermaid
xychart-beta
    title "minhdevtry/agy-byom 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 153
    line [12, 89, 120, 128, 137, 141]
```

2026-12-02 12 → 2026-12-07 141（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `24f18f52c3a4` · [字段定义](../../DATASET.md)*
