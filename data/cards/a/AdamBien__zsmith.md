# AdamBien/zsmith

⭐ 21 · Java · MIT · 推送 2026-12-25 · [GitHub](https://github.com/AdamBien/zsmith) · [官网](https://bce.design) · 个人维护

**零依赖 Java 25 AI Agent 框架：单 jar 提供 agentic loop 与工具执行**

面向 Java 开发者的 AI agent 框架，整个实现为一个 296 KB jar，仅依赖 JDK 25，无外部库。提供 Agent API、agentic loop、工具执行、SKILL.md 支持、子代理、工具权限（allow/deny/confirm）与分层配置加载。默认接入 Anthropic API，亦可指向 OpenAI 兼容端点或 Amazon Bedrock；Apple Silicon 上可通过可选的 LightMetal jar 做本机 GGUF 推理。`zsinstall` 脚本下载预构建 jar，无需构建；`withConsole(port)` 可将代理以自带浏览器 UI 的 HTTP 服务暴露。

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

- 单 296 KB jar，零外部依赖，仅用 JDK 25
- agentic loop、工具执行、子代理与 SKILL.md 支持
- 工具权限三级控制与多文件分层属性加载
- 可选 LightMetal 在 Apple Silicon 上本机 GGUF 推理，无需 API key

## 适用场景

- 用纯 Java 编写带工具调用的 agent，不引入其他依赖
- 将文件/脚本工具沙箱化后交给 agent 操作代码库
- 在 Apple Silicon 上以本地 GGUF 模型无网络运行 agent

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-18", "2026-12-20", "2026-12-27"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-28 17 → 2026-12-27 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9576dab7c074` · [字段定义](../../DATASET.md)*
