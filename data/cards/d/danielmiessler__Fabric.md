# danielmiessler/Fabric

⭐ 45,033 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**为命令行用户组织和复用 AI 提示词（Patterns）的开源框架**

Fabric 以提示词（Patterns）为基本单元，按真实任务组织众包提示词集合，用户可在自己惯用的工具中调用，也可通过 Fabric 自带的命令行界面直接使用。核心机制包括：多供应商接入（README 更新日志列出 71+ 个 provider）、REST API 服务器、模式工作流（YAML/JSON 链式组合）、网页搜索标志、YouTube 转录、语音转文字，以及 10 种语言的界面本地化。安装提供一键脚本、预编译二进制、Homebrew/AUR/Winget/Scoop 包管理器、Go 源码安装和 Docker 镜像。定位是解决 AI 功能集成进个人工作流的问题（README 自述 'integration problem'）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 100,252 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 76,472(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 按任务组织的众包提示词（Patterns）集合，支持自定义 Pattern
- 接入大量 AI 供应商与本地运行时（llama.cpp、Ollama、Apple Foundation Models 等）
- REST API 服务器与 Swagger 文档、工作流链式组合、代码块提取
- 多语言本地化（含中文）与 ARM 平台二进制

## 适用场景

- 在终端里用统一的 CLI 调用不同 AI 供应商执行总结、写作、评分等任务
- 收集和管理自己常用的高质量提示词并在多个工具间复用
- 提取 YouTube 视频与播客的重点内容
- 把长文档、论文转成摘要或可读说明

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 44785 --> 45055
    line [44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964, 44968, 44972, 44991, 45000, 45009, 45013, 45017, 45025, 45027, 45033, 45033]
```

2026-11-30 44,807 → 2026-12-29 45,033（+226）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c90d63113a13` · [字段定义](../../DATASET.md)*
