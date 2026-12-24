# jedarden/CLASP

⭐ 28 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jedarden/CLASP) · [官网](https://jedarden.com/projects/clasp/) · 个人维护

**让 Claude Code 接任意 LLM 提供商的 Go 代理**

用 Go 编写的轻量代理，位于 Claude Code 与所选 LLM 提供商之间，实时将 Anthropic Messages API 翻译为 OpenAI Chat Completions API。不修改、不分叉 Claude Code，通过设置 ANTHROPIC_BASE_URL 指向代理即可使用。支持 SSE 流式、tool_use/tool_result 双向翻译、Claude 模型分层（Opus/Sonnet/Haiku）到不同模型的多提供商路由、响应缓存、限流、API key 认证与 Prometheus 指标。npm 单包捆绑安装 Claude Code；CI 由 Argo Workflows 构建。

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

- Anthropic Messages API ↔ OpenAI Chat Completions 实时协议翻译（含工具调用与 SSE 流式）
- Opus/Sonnet/Haiku 分层多提供商路由，可混合云与本地模型
- 响应缓存（LRU、TTL、仅缓存 temperature=0 的非流式请求）
- 提供 /metrics、/metrics/prometheus 监控端点与 API key 认证

## 适用场景

- 让 Claude Code 走 OpenAI/Azure/OpenRouter 等后端运行
- 用 Ollama/vLLM 本地模型驱动 Claude Code 工具流
- 按任务复杂度把不同模型分层路由以控制成本

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Run Claude Code against any LLM provider — OpenAI, Azure, Gemini, Ollama, vLLM, or any OpenAI-compatible endpoint. C
> L6: Claude Code  →  CLASP (:8080)  →  OpenAI / Azure / OpenRouter / Ollama / custom

## 星数曲线

```mermaid
xychart-beta
    title "jedarden/CLASP 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-22", "2026-12-24"]
    y-axis "stars" 26 --> 29
    line [28, 27, 28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c94e9454237d` · [字段定义](../../DATASET.md)*
