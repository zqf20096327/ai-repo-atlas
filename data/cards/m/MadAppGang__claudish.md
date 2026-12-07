# MadAppGang/claudish

⭐ 1,021 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/MadAppGang/claudish) · [官网](https://claudish.com) · 组织维护

**用任意模型运行 Claude Code 的本地代理 CLI**

Claudish 是一个 CLI 工具，通过在本地启动一个 Anthropic API 兼容的代理服务器，让 Claude Code 以其他 AI 模型运行。支持经 OpenRouter 的 580+ 模型、多家云厂商直接接入，以及 Ollama、LM Studio、vLLM、MLX 等本地模型；可用已有订阅经 OAuth 登录（BYOK）。提供 monitor 模式记录流量、成本追踪、JSON 输出、多模型角色映射（opus/sonnet/haiku）与 MCP 服务器模式。前置条件为已安装 Claude Code 且至少具备一个 API key 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Anthropic API 兼容代理，使 Claude Code 运行任意模型
- 支持云厂商直接接入与 Ollama/LM Studio/vLLM/MLX 本地模型
- OAuth 登录复用已有订阅，支持 monitor 流量记录与成本追踪
- 模型角色映射与权限分类器可单独路由到 Anthropic

## 适用场景

- 用已有的 Gemini/ChatGPT/Kimi 订阅驱动 Claude Code
- 本地运行模型实现代码不出本机的离线编码
- 在多个模型间切换并对比成本
- 通过 monitor 模式调试 Claude Code 的 API 流量

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Claudish** (Claude-ish) is a CLI tool that allows you to run Claude Code with any AI model by proxying requests t
> L16: - **Cloud:** OpenRouter (580+ models), Google Gemini, OpenAI, MiniMax, Kimi, GLM, Z.AI, Sakana Fugu, OllamaCloud, O

## 星数曲线

```mermaid
xychart-beta
    title "MadAppGang/claudish 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1006 --> 1023
    line [1007, 1014, 1013, 1014, 1015, 1017, 1018, 1019, 1020, 1021, 1022, 1021, 1021]
```

2026-11-07 1,007 → 2026-12-07 1,021（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `46015ca6212d` · [字段定义](../../DATASET.md)*
