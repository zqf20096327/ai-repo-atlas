# goodspb/piji

⭐ 31 · Java · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/goodspb/piji) · 组织维护

**终端里的 Java 编码 agent，含可复用的 Java agent 库**

遵循 Pi 设计的终端编码 agent：提供 read/write/edit/bash 四个核心工具，会话以树结构保存、可分支与恢复，对话临近上下文窗口时自动压缩。提供交互、print、JSON、RPC 四种运行模式，支持 Agent Skills 标准的技能与可复用 prompt。本体由三个 Maven 模块构成（流式 LLM API、agent 循环、编码 agent），供 Java 21 开发者单独引入构建自己的 agent；CLI 通过 GraalVM 打包为单个原生二进制，也可用 Homebrew 或 JVM 包安装。1.0 前可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 GraalVM 原生二进制，另有可运行于 Java 21 的 JVM 包
- piji-ai/piji-agent/piji-coding-agent 三个 Maven 模块可独立使用
- 会话以树结构保存，支持分支、恢复与 /compact 上下文压缩
- 扩展机制支持 jar 与任意语言的 JSON-RPC 进程

## 适用场景

- 在终端里让 agent 读取、编辑代码并运行 bash 完成编码任务
- 用 piji-ai 库在 Java 项目中调用多家流式 LLM API
- 通过 RPC 模式让编辑器或其他语言程序驱动 agent
- 用技能与 prompt 目录定制可复用的工作流命令

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A coding agent for the terminal, and the Java libraries it is built from.
> L6: tools (`read`, `write`, `edit`, `bash`), sessions saved as a tree you can branch and resume, and a streaming LLM
> L128: |`piji-ai`|Streaming LLM API: messages, providers (Anthropic, OpenAI Responses, Google Gemini, OpenAI-compatible),

## 星数曲线

```mermaid
xychart-beta
    title "goodspb/piji 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 33
    line [8, 23, 31]
```

2026-12-23 8 → 2026-12-25 31（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e23316de08c3` · [字段定义](../../DATASET.md)*
