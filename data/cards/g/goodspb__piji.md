# goodspb/piji

⭐ 57 · Java · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/goodspb/piji) · 个人维护

**Java 21 编写的终端编程 Agent，提供可复用的 Agent 库**

面向终端的编程 agent，遵循 Pi 的设计：read/write/edit/bash 四个核心工具、可分支与恢复的树状会话、流式 LLM API。通过 GraalVM 打包为单一原生二进制，另提供 Maven Central 上的三个 Java 模块（LLM API、agent 循环、编码工具）供自行构建 agent。支持 interactive/print/JSON/RPC 四种模式、Agent Skills 标准的技能、可复用 prompts、上下文压缩与 jar/进程两种扩展机制。声明处于早期阶段，1.0 前可能有破坏性变更。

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

- read/write/edit/bash 四工具 agent 循环，会话以树状保存可分支恢复
- GraalVM 单一原生二进制，另提供 piji-ai/piji-agent/piji-coding-agent 三个 Maven 模块
- 遵循 Agent Skills 标准的技能目录与可复用 prompts（支持参数占位）
- jar 与 JSON-RPC 进程两种扩展机制，--mode rpc 供编辑器等程序驱动

## 适用场景

- 在终端里让 agent 修复失败的测试、批量执行文件编辑
- 通过 RPC 模式把 agent 集成进编辑器或其他程序
- 用其 Java 库自建带工具调用与流式输出的 agent 服务

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A coding agent for the terminal, and the Java libraries it is built from.
> L5: piji follows the design of Pi: a small, readable agent loop, four core
> L129: |`piji-ai`|Streaming LLM API: messages, providers (Anthropic, OpenAI Responses, Google Gemini, OpenAI-compatible),

## 星数曲线

```mermaid
xychart-beta
    title "goodspb/piji 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 61
    line [8, 23, 31, 37, 42, 45, 51, 54, 57]
```

2026-12-23 8 → 2027-01-01 57（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `eb9345357245` · [字段定义](../../DATASET.md)*
