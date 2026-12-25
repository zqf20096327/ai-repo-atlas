# huggingface/tau

⭐ 3,123 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/huggingface/tau) · [官网](http://twotimespi.dev/) · 组织维护

**终端里的极简 Python 编码 Agent，兼作教学示例**

Tau 是运行在终端的编码 Agent：用户输入自然语言请求，它读取文件、编辑代码、执行命令并维护持久化会话历史，同时流式输出过程。分三层实现：tau_ai 将各模型提供商转换为统一事件流，tau_agent 提供可复用的 harness（消息、工具、事件循环、会话原语），tau_coding 提供 CLI/TUI 与编码工具。项目定位兼顾实用与教学，展示编码 Agent 的构建方式；核心不依赖具体 UI 框架，前端通过事件流消费。需 Python 3.12+，需连接模型提供商后使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- read/write/edit/bash 内置编码工具与持久化 JSONL 会话（支持恢复与分支）
- Provider-neutral 事件流，可驱动 TUI、print 模式或自定义前端
- 支持 OpenAI、Anthropic、OpenRouter、Hugging Face 及自定义 OpenAI 兼容端点（含本地模型）
- 上下文核算与手动/自动压缩；可作 Python 库使用 AgentHarness

## 适用场景

- 在终端用自然语言解释仓库、补测试、修复堆栈跟踪
- 脚本中用 tau -p 一次性执行提示
- 学习编码 Agent 的分层架构与构建方式
- 基于 AgentHarness 构建自己的前端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **Tau is a coding agent that lives in your terminal.** You type requests like
> L24: Tau is also meant to be read. It is a teaching project for understanding the
> L32: - `tau_ai` translates model providers into Tau's provider-neutral stream.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/tau 星数(近 23 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3076 --> 3128
    line [3080, 3084, 3086, 3087, 3091, 3095, 3094, 3095, 3098, 3101, 3103, 3106, 3109, 3111, 3113, 3115, 3114, 3115, 3116, 3120, 3123, 3124, 3123]
```

2026-11-26 3,080 → 2026-12-25 3,123（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f645df2d6ada` · [字段定义](../../DATASET.md)*
