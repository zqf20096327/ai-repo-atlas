# danielmiessler/Fabric

⭐ 44,991 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**命令行 AI 提示词框架：让用户在任意工具中应用 AI 任务**

开源框架，将众包收集的 AI 提示词（Patterns）按现实任务组织，供用户在命令行或自己惯用的工具中调用；内置 REST API 服务器与 Swagger 文档，支持从 YouTube 提取要点、论文摘要、代码解释等任务模式。以 Go 编写，提供安装脚本、二进制包、Homebrew/AUR/Winget/Scoop 包管理器及 Docker 镜像多种安装途径；模型后端通过插件接入多个厂商与 OpenAI 兼容服务，支持按 pattern 配置模型映射，界面支持 10 种语言。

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

- 按任务组织的众包提示词集合（Patterns），可在命令行直接调用
- REST API 与 Swagger/OpenAPI 文档，便于集成到其他工具
- 接入多家原生厂商及大量 OpenAI 兼容供应商，支持本地模型（Ollama、LM Studio）
- 提供二进制、包管理器、源码（Go）、Docker 多种安装方式

## 适用场景

- 在命令行中用统一界面调用不同厂商的模型完成总结、写作等任务
- 把 YouTube 视频和播客提取为要点笔记
- 汇总和版本化管理自己常用的 AI 提示词
- 通过 REST API 把提示词能力集成进自己的应用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L253: Fabric supports a wide range of AI providers:

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 44659 --> 45021
    line [44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964, 44968, 44972, 44991]
```

2026-11-22 44,689 → 2026-12-21 44,991（+302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5992d78af2db` · [字段定义](../../DATASET.md)*
