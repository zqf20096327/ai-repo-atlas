# Oaklight/llm-rosetta

⭐ 101 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Oaklight/llm-rosetta) · [官网](https://llm-rosetta.readthedocs.io) · 个人维护 · 中文 README

**LLM API 格式双向转换库与自托管网关：OpenAI/Anthropic/Google 格式互通**

通过中央中间表示（IR）在 OpenAI、Anthropic、Google 等线协议格式间做双向转换，覆盖请求、响应、流式块与工具调用。提供四个层级：单值转换工具箱、原始转换器、一次调用完成 source→IR→target 的 Pipeline，以及带路由、密钥轮换、故障转移、限流与日志的自托管网关。Python 3.11+ 零第三方运行时依赖。定位为 Claude Code、Codex CLI、Aider 等 CLI 客户端的后端，转换过程可能存在有损转换并以警告形式报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hub-and-spoke IR 架构：每种格式只需一个双向转换器即可任意互转
- 自托管网关支持加权轮询路由、密钥轮换、故障转移与限流
- Python 3.11+ 零第三方运行时依赖
- 内置管理台管理 providers、模型、API key 与可观测性数据

## 适用场景

- 让只说 OpenAI 格式的客户端调用 Anthropic/Google 模型
- 会话中途切换 provider 时转换已有的对话记录（含工具调用与推理块）
- 在自有上游凭据与路由的前提下自建 API 网关
- 应用以 IR 形式保存对话历史，仅在调用边界渲染为具体方言

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: Representation (IR). Use it as a Python library, or run the self-hosted gateway
> L267:  failover, rate limits, request log, metrics, error dumps and a usage report.

## 星数曲线

```mermaid
xychart-beta
    title "Oaklight/llm-rosetta 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-21", "2026-11-25", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 91 --> 104
    line [94, 92, 95, 97, 99, 100, 103, 102, 101, 102, 100, 101, 101]
```

2026-11-02 94 → 2026-12-05 101（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c4163e6f35d4` · [字段定义](../../DATASET.md)*
