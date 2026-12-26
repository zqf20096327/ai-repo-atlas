# danielmiessler/Fabric

⭐ 45,027 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**组织众包 AI 提示词的命令行框架，让用户随处应用 AI**

开源的 AI 增强框架，将提示词（Patterns）按真实任务组织为可复用单元，提供 CLI、REST API、Web App 等多种接口。内置覆盖摘要 YouTube/播客、写作、论文总结、代码解释等生活与工作场景的模式集合，支持顺序模式组合的 Workflow、多语言界面与 12 种独立网页搜索标志。通过多种 AI 提供商后端调用模型，安装途径含一键脚本、二进制包、Homebrew/Winget/Scoop/AUR、Go 源码与 Docker 镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 按真实任务组织的众包提示词集合（Patterns），可在 CLI/API/Web App 中使用
- 支持大量 AI 提供商后端，含 Claude Code、llama.cpp、Apple Foundation Models 等本地通道
- --workflow 支持多模式顺序组合，前一步输出作为下一步输入
- 提供 Swagger/OpenAPI 的 REST API 与 Docker 镜像（Docker Hub/GHCR）

## 适用场景

- 在命令行中对 YouTube 视频或长文做摘要提取
- 按自己的文风生成文章或社交媒体帖子
- 用流水线方式串联多个提示词模式处理内容
- 通过 REST API 把提示词模式集成到自己的工具链

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L69: - v1.4.668 (Dec 26, 2026) — **Many More AI Providers**: Since April, the README's provider list has grown by 71 pro

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 44754 --> 45049
    line [44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964, 44968, 44972, 44991, 45000, 45009, 45013, 45017, 45025]
```

2026-11-27 44,778 → 2026-12-26 45,025（+247）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `70ac0b01e515` · [字段定义](../../DATASET.md)*
