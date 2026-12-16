# danielmiessler/Fabric

⭐ 44,941 · Go · MIT · 推送 2026-12-14 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**用众包 AI 提示词库在任意工具中处理任务的框架**

开源命令行框架，将按任务组织的提示词（Patterns）集中收集、管理并接入多种 LLM 后端，供用户在常用工具或 CLI 中直接调用；提供 REST API 与 Swagger 文档、按 Pattern 配置模型映射、多语言 setup 提示、语音转写（--transcribe-file）等功能。提供 Unix/Windows 一键安装脚本、Homebrew/AUR/Winget/Scoop 包管理器、二进制下载、Go 源码安装与 Docker 镜像。更新日志中列有新增供应商接入与 i18n 支持记录。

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

- 按真实任务组织众库提示词（Patterns），可作命令行接口使用
- 原生接入 OpenAI、Anthropic、Gemini、Ollama、Azure OpenAI、Bedrock 等供应商
- 支持数十家 OpenAI 兼容供应商与按 Pattern 的模型映射
- 提供 REST API、Swagger 文档与 Docker 镜像部署

## 适用场景

- 在命令行中对任意内容应用可复用的提示词模板
- 集中管理自己收藏的提示词并跨工具调用
- 提取 YouTube/播客要点、总结论文等日常任务处理

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L253: Fabric supports a wide range of AI providers:

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 44618 --> 44970
    line [44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941]
```

2026-11-17 44,647 → 2026-12-16 44,941（+294）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a53a9612638b` · [字段定义](../../DATASET.md)*
