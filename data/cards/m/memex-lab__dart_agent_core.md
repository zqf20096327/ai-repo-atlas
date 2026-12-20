# memex-lab/dart_agent_core

⭐ 49 · Dart · MIT · 推送 2026-11-24 · [GitHub](https://github.com/memex-lab/dart_agent_core) · [官网](https://memexlab.ai) · 组织维护 · 中文 README

**给 Flutter/Dart 开发者的有状态 AI Agent 构建库**

纯 Dart 实现完整 Agent 循环的库：工具调用、状态持久化、多轮记忆、技能系统、上下文压缩、MCP 接入、子 Agent 委托与规划，并自带评测套件（任务、grader、record/replay、pass@k 指标）。通过统一 LLMClient 接入多家服务商，编排层全部在 Dart 内完成，无需 Python/Node 后端，面向在 Flutter 应用中构建工具型 Agent 的开发者。支持六个平台并兼容 WASM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 LLMClient 接入 OpenAI/Gemini/Claude 及 OpenAI 兼容 API
- SKILL.md 文件系统技能与纯 Dart 技能两种模式
- Agent 评测套件：graders、record/replay、pass@k/pass^k 指标
- MCP 支持：stdio 与 Streamable HTTP 传输、渐进式披露桥接工具

## 适用场景

- 在 Flutter 移动应用中嵌入工具型 AI Agent
- 不引入 Python/Node 后端、纯 Dart 完成 Agent 编排
- 对自建 Agent 跑评测并用 record/replay 复现问题
- 通过 MCP 让 Agent 调用本地或远程工具服务器

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: `dart_agent_core` is a mobile-first, local-first Dart library that implements a full agentic loop with tool use, st
> L40: `dart_agent_core` runs on all six Dart/Flutter platforms — **Android, iOS, Web, Windows, macOS, and Linux** — and i

## 星数曲线

```mermaid
xychart-beta
    title "memex-lab/dart_agent_core 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-19", "2026-12-20"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-21 47 → 2026-12-20 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8b383c51bcf8` · [字段定义](../../DATASET.md)*
