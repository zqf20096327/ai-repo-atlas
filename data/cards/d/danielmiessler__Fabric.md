# danielmiessler/Fabric

⭐ 44,841 · Go · MIT · 推送 2026-12-01 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**给开发者的 AI 提示词（Pattern）组织与命令行调用框架**

开源框架，用于组织和使用 AI 提示词：将提示词按真实任务组织为 Patterns（如视频摘要、论文总结、写作、代码解释等），支持命令行、REST API 与 Swagger 文档方式调用，并可将 Patterns 设为别名直接执行。接入大量 AI 提供商（原生集成与 OpenAI 兼容两类），支持按 Pattern 配置模型映射、多语言界面与 Docker 运行。安装覆盖一键脚本、二进制、Homebrew/AUR/Winget/Scoop 与 Go 源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 100,252 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 76,472(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 将提示词组织为可复用的 Patterns，覆盖摘要、写作、代码解释等任务
- CLI、REST API 与 Swagger 交互文档多种使用方式
- 原生集成 OpenAI、Anthropic、Gemini、Ollama、Bedrock 等，另有数十家 OpenAI 兼容提供商
- 支持按 Pattern 配置模型映射（FABRIC_MODEL_PATTERN_NAME）

## 适用场景

- 在命令行中用统一的 Pattern 调用不同 AI 提供商完成任务
- 收集管理自己的常用提示词并在多个工具中复用
- 本地搭建 REST API 供其他应用调用提示词工作流

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L251: ### Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 44371 --> 44883
    line [44511, 44521, 44413, 44585, 44595, 44603, 44613, 44627, 44636, 44643, 44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841]
```

2026-11-01 44,511 → 2026-12-04 44,841（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d88aef438db0` · [字段定义](../../DATASET.md)*
