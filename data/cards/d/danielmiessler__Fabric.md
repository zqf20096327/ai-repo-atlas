# danielmiessler/Fabric

⭐ 45,009 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**用众包 AI 提示词解决具体任务的模块化命令行框架**

以命令行为主要接口的开源框架，将 AI 提示词组织为按真实任务分类的 Patterns（如总结视频/播客、摘要论文、解释代码等），支持用户收集、组织与复用提示词，并可为每个 Pattern 设置别名直接作为命令使用。支持配置多个 AI 提供商与按 Pattern 映射模型，内置 REST API 与 Swagger 文档，安装方式覆盖脚本安装、二进制包、Homebrew/AUR/Winget/Scoop、Go 源码与 Docker。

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

- 将提示词组织为 Patterns 并支持命令别名直接调用
- 原生接入多家提供商并兼容大量 OpenAI 兼容端点
- 支持按 Pattern 配置模型映射（环境变量）
- 提供 REST API 与 Swagger/OpenAPI 文档界面

## 适用场景

- 在命令行中对视频、论文、文档运行总结与提取类提示词
- 集中管理与版本化自己常用的 AI 提示词
- 通过 REST API 将 Patterns 集成到其他工具中

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L251: ### Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 44712 --> 45036
    line [44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964, 44968, 44972, 44991, 45000, 45009]
```

2026-11-24 44,739 → 2026-12-23 45,009（+270）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a79f0c523ff3` · [字段定义](../../DATASET.md)*
