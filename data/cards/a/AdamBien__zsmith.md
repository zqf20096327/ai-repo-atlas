# AdamBien/zsmith

⭐ 21 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AdamBien/zsmith) · [官网](https://bce.design) · 个人维护

**Java 25 零依赖 AI agent 框架：单 jar 实现工具执行与代理循环**

面向 Java 开发者的 agent 框架，整个实现为一个 296 KB 的 jar，仅依赖 JDK 25，无外部库。提供 agentic loop、工具执行、子代理与 SKILL.md 支持，附带文件读写沙箱、权限确认、分层 properties 配置、日志分流与超时控制。默认走 Anthropic API，也可接 Amazon Bedrock 或任何 OpenAI 兼容端点（Ollama、LM Studio、llama.cpp、vLLM）；Apple Silicon 上可经 LightMetal 做本地 GGUF 推理。安装用 zsinstall 脚本拉取预构建 jar，从源码构建需 zb（非 Maven/Gradle）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 296 KB jar，仅依赖 JDK 25，无外部库
- agentic loop、工具执行、子代理与 SKILL.md 支持
- 内置 web console（withConsole）与工具权限确认机制
- 支持本地 GGUF 推理（LightMetal，Apple Silicon）

## 适用场景

- 在纯 Java 项目里构建带工具调用的 agent
- 通过 Ollama/llama.cpp 等本地端点无 key 运行 agent
- 用沙箱文件工具限制 agent 的文件访问范围

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Zero-dependency AI agent harness with tool execution, SKILL.md and agentic loop support. The entire agent implementa
> L10: - **An LLM**: an **Anthropic API key** (`anthropic.api.key` in `~/.zsmith/app.properties` or as a system property) 
> L70: var agent = new Agent("calculator", "You are a helpful assistant.")

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/zsmith 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-11-30", "2026-12-18", "2026-12-20", "2026-12-23"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-24 17 → 2026-12-23 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d1987a50c579` · [字段定义](../../DATASET.md)*
