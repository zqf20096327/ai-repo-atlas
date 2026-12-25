# AdamBien/zsmith

⭐ 21 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AdamBien/zsmith) · [官网](https://bce.design) · 个人维护

**Java 25 零依赖 AI agent 框架：单 jar 实现工具执行与代理循环**

一个仅依赖 JDK 25 的 AI agent harness，整个实现打包为约 296 KB 的单个 jar。提供 agentic loop、工具执行、工具配置档（含沙箱文件工具与权限分级 allow/deny/confirm）、SKILL.md 支持、子代理及可在代理自身上启动的终端式 Web 控制台。默认对接 Anthropic API，也可用 Amazon Bedrock、OpenAI 兼容端点（Ollama、LM Studio、llama.cpp、vLLM）或经 LightMetal 在 Apple Silicon 上本地 GGUF 推理。通过 zsinstall 脚本获取预构建 jar，从源码构建需 zb 而非 Maven/Gradle。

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

- 单 jar（约 296 KB）零外部依赖，仅用 JDK 25
- agentic loop、工具执行、子代理与 SKILL.md 支持
- 三层工具权限分级与目录沙箱机制
- withConsole(port) 提供内置于同一 jar 的浏览器控制台

## 适用场景

- 在纯 Java 25 环境中构建带工具调用的 agent
- 用 LightMetal 在 Apple Silicon 上无 key 无网络做本地 GGUF 推理
- 为 Java 应用添加需要确认/沙箱控制的文件操作 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Zero-dependency AI agent harness with tool execution, SKILL.md and agentic loop support. The entire agent implementa
> L10: - **An LLM**: an **Anthropic API key** (`anthropic.api.key` in `~/.zsmith/app.properties` or as a system property) 

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/zsmith 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-26 17 → 2026-12-25 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `aa6da5b3688c` · [字段定义](../../DATASET.md)*
