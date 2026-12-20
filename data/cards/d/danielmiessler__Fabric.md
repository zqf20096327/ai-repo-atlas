# danielmiessler/Fabric

⭐ 44,972 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**面向个人与命令行用户的 AI 提示词组织与调用框架**

开源框架，将众包收集的提示词组织为按任务分类的 Patterns，供用户在各工具中调用，也可直接以 CLI 使用。提供 REST API、Swagger 文档、按 Pattern 的模型映射、10 种语言的安装文案 i18n，以及 YouTube/播客提取、论文摘要、代码解释等内置 Pattern。安装支持一键脚本、二进制包、多平台包管理器与 Docker，源码安装需 Go 环境。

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

- 众包 Patterns 提示词集合，可自定义扩展
- CLI 与 REST API 双入口，支持按 Pattern 配置模型映射
- 支持原生接入多家 AI 提供商及大量 OpenAI 兼容供应商
- 提供一键安装脚本、包管理器、二进制与 Docker 多种安装途径

## 适用场景

- 在命令行中对任意内容套用摘要/评分/改写等 Pattern
- 统一管理个人常用提示词并在多工具中调用
- 通过 REST API 把 Pattern 能力接入自己的工作流

## 场景标签

`提示工程` `AI 写作` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L251: ### Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 44655 --> 45000
    line [44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964, 44968, 44972]
```

2026-11-21 44,683 → 2026-12-20 44,972（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b3d352970c9e` · [字段定义](../../DATASET.md)*
