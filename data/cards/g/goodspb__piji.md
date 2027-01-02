# goodspb/piji

⭐ 57 · Java · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/goodspb/piji) · 组织维护

**终端里的 Java 编码 agent CLI 与可复用的 agent 库**

以 Java 21 实现的终端编码 agent，遵循 Pi 的设计：精简 agent 循环、read/write/edit/bash 四个核心工具、可分支与恢复的树状会话、支持多家供应商的流式 LLM API，并通过 GraalVM 打包为单个原生二进制。同时以库优先方式提供 piji-ai、piji-agent、piji-coding-agent 三个 Maven 模块，供开发者独立构建 agent 或 HTTP 服务。支持 Agent Skills 标准的技能、可复用提示词、上下文压缩、jar 与进程两类扩展，以及 JSON-RPC 模式供编辑器等程序驱动。当前状态声明为 early，1.0 前可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 四个核心工具与可分支/恢复的树状会话
- 单个 GraalVM 原生二进制，另提供 JVM 发行包
- 库优先：piji-ai/piji-agent/piji-coding-agent 三个 Maven 模块可独立使用
- 扩展机制支持 jar 与任意语言的 JSON-RPC 进程

## 适用场景

- 在终端里让 agent 读写代码、执行 shell 并修复测试
- 用 Java 库自建 agent 循环或通过 HTTP 提供 agent 服务
- 用技能与提示词定制编码工作流
- 通过 RPC 模式把 agent 集成进编辑器或其他程序

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A coding agent for the terminal, and the Java libraries it is built from.
> L125: piji is library-first. The CLI sits on top of three modules you can use on their own:
> L129: |`piji-ai`|Streaming LLM API: messages, providers (Anthropic, OpenAI Responses, Google Gemini, OpenAI-compatible),

## 星数曲线

```mermaid
xychart-beta
    title "goodspb/piji 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 61
    line [8, 23, 31, 37, 42, 45, 51, 54, 57, 57]
```

2026-12-23 8 → 2027-01-02 57（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `08c785d61528` · [字段定义](../../DATASET.md)*
