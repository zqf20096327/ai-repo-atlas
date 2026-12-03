# MadAppGang/claudish

⭐ 1,021 · TypeScript · 推送 2026-12-02 · [GitHub](https://github.com/MadAppGang/claudish) · [官网](https://claudish.com) · 组织维护

**本地代理 CLI：让 Claude Code 使用任意厂商模型运行**

Claudish 是一个 CLI 工具，通过在本地启动 Anthropic API 兼容代理服务器，使 Claude Code 可以调用其他 AI 模型。支持通过订阅登录（OAuth）或自带 API key 接入 OpenRouter、Google、OpenAI、Kimi、GLM、Alibaba 等云厂商，以及 Ollama、LM Studio、vLLM、MLX 本地运行时；提供 provider@model 路由语法、会话中切换模型、成本跟踪、JSON 输出、MCP 服务器模式与 Claude Code 标志透传。前提是本机已安装 Claude Code CLI 且至少配置一个 API key 或本地模型。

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

- 本地 Anthropic API 兼容代理，令 Claude Code 运行任意模型
- 支持订阅 OAuth 登录（ChatGPT Plus、Gemini、Kimi、GLM 等）与 BYOK 两种方式
- 本地模型路径：Ollama/LM Studio/vLLM/MLX，代码不出本机
- 支持 --mcp 服务器模式、成本跟踪、并行实例隔离代理

## 适用场景

- 用已有的多厂商订阅或 API key 驱动 Claude Code 编码
- 通过本地 Ollama/LM Studio 模型离线运行编码代理
- 在同一会话中切换不同模型并跟踪成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Claudish** (Claude-ish) is a CLI tool that allows you to run Claude Code with any AI model by proxying requests t
> L16: - **Cloud:** OpenRouter (580+ models), Google Gemini, OpenAI, MiniMax, Kimi, GLM, Z.AI, Sakana Fugu, OllamaCloud, O
> L17: - **Local:** Ollama, LM Studio, vLLM, MLX

## 星数曲线

```mermaid
xychart-beta
    title "MadAppGang/claudish 星数(近 12 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-03"]
    y-axis "stars" 1006 --> 1022
    line [1013, 1007, 1014, 1013, 1014, 1015, 1017, 1018, 1019, 1020, 1021, 1021]
```

2026-10-31 1,013 → 2026-12-03 1,021（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `65b02fccfb36` · [字段定义](../../DATASET.md)*
