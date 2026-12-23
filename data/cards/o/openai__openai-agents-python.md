# openai/openai-agents-python

⭐ 31,489 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-agents-python) · [官网](https://openai.github.io/openai-agents-python/) · 组织维护

**为开发者提供构建多 Agent 工作流的 Python SDK**

OpenAI 官方的 Python Agents SDK，用于构建多 Agent 工作流。核心概念包括配置了指令、工具、护栏与交接的 Agent，函数/MCP/托管工具调用，输入输出校验护栏，人在环路机制，会话历史管理，以及内置的运行追踪（Tracing）用于查看和调试工作流。支持四种运行方式：文本 Agent、沙箱 Agent（容器内长时任务）、Realtime Agent（WebSocket 语音）与语音管线（语音转文字→Agent→文字转语音）。要求 Python 3.10+，需设置 OPENAI_API_KEY 运行示例。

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

- 多 Agent 委派：Agents as tools 与 Handoffs 机制
- 内置护栏、人在环路与会话历史管理
- 内置 Tracing 追踪 Agent 运行以调试工作流
- 语音管线：speech-to-text、Agent 工作流与 text-to-speech 组合

## 适用场景

- 构建需要多个 Agent 协作交接的任务流
- 搭建带输入输出校验和人工审核的 Agent 应用
- 构建低延迟实时语音 Agent 或语音管线
- 在沙箱容器中运行需要操作文件和执行命令的长时任务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: The OpenAI Agents SDK is a lightweight yet powerful framework for building multi-agent workflows. It is provider-agn
> L12: 1. **Agents**: LLMs configured with instructions, tools, guardrails, and handoffs
> L21: 1. **Tracing**: Built-in tracking of agent runs, allowing you to view, debug and optimize your workflows

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-agents-python 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 30748 --> 31556
    line [30815, 30845, 30875, 30889, 30903, 30910, 30936, 30961, 30982, 31014, 31045, 31062, 31074, 31085, 31126, 31152, 31162, 31184, 31227, 31259, 31289, 31325, 31360, 31380, 31409, 31461, 31489]
```

2026-11-24 30,815 → 2026-12-23 31,489（+674）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a1b2ecd572fe` · [字段定义](../../DATASET.md)*
