# danielmiessler/Fabric

⭐ 44,968 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**用众包 AI 提示词（Patterns）增强人类任务的 CLI/框架**

Fabric 将提示词组织为可复用的 Patterns 集合，覆盖视频/播客提取、论文总结、写作、代码解释、文档改写等任务，用户可通过 CLI 直接调用，也可把 Patterns 集成到自己的工具中；同时提供 REST API 服务器。以 Go 编写，通过安装脚本、brew/winget/scoop、二进制包、Docker 镜像或 go install 安装。支持大量 AI 提供商的原生接入与 OpenAI 兼容端点，可按 pattern 配置模型映射，支持多语言界面。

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

- 按真实任务组织的众包提示词库（Patterns）
- CLI 与 REST API 两种使用方式
- 大量提供商原生接入及 OpenAI 兼容端点支持
- 按 pattern 配置模型映射（环境变量）

## 适用场景

- 在命令行中调用总结、写作、代码解释等预设 Pattern
- 把常用提示词集中管理并在不同工具间复用
- 通过 OpenAI 兼容接口接入多个模型服务商
- 运行 REST API 供其他应用调用 Patterns

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 44630 --> 44994
    line [44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964]
```

2026-11-19 44,660 → 2026-12-18 44,964（+304）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5f4c04580a52` · [字段定义](../../DATASET.md)*
