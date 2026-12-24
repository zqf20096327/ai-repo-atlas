# openai/openai-agents-python

⭐ 31,518 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-agents-python) · [官网](https://openai.github.io/openai-agents-python/) · 组织维护

**供开发者构建多 agent 工作流的 Python SDK**

OpenAI 官方的 Python SDK，用于构建多 agent 工作流，宣称 provider-agnostic，支持 OpenAI Responses 与 Chat Completions API 及 100+ 其他 LLM。核心概念包括 Agent（配置指令、工具、护栏、handoff）、沙箱 agent（容器内长时间任务）、实时 agent（WebSocket 语音）、语音管线（STT→agent→TTS）、guardrails、human-in-the-loop、会话历史管理与内置 tracing。Python 3.10+，pip/uv 安装，voice 与 redis 为可选依赖组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 88,401 位贡献者
- 涨星:近 1 天 **+23**(自 20261016 起算)
- 安装:pypi 包 `openai-agents` 月下载 12,449,784
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- Agents-as-tools 与 handoff 的 agent 间委托机制
- 沙箱 agent：文件检查、命令执行、补丁应用、跨任务状态保留（本地 Unix 或 Docker/托管沙箱客户端）
- RealtimeAgent 基于 WebSocket 的低延迟语音/多模态体验
- 内置 tracing 追踪 agent 运行以查看、调试与优化工作流

## 适用场景

- 构建多 agent 协作工作流并做任务 handoff
- 搭建语音 agent 管线（语音转文本→agent→语音合成）
- 需要输入输出校验与人工介入环节的 agent 应用
- 需要追踪调试 agent 运行链路的开发场景

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The OpenAI Agents SDK is a lightweight yet powerful framework for building multi-agent workflows. It is provider-agn
> L12: 1. **Agents**: LLMs configured with instructions, tools, guardrails, and handoffs

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-agents-python 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30778 --> 31585
    line [30845, 30875, 30889, 30903, 30910, 30936, 30961, 30982, 31014, 31045, 31062, 31074, 31085, 31126, 31152, 31162, 31184, 31227, 31259, 31289, 31325, 31360, 31380, 31409, 31461, 31489, 31518]
```

2026-11-25 30,845 → 2026-12-24 31,518（+673）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3cd8b96354da` · [字段定义](../../DATASET.md)*
