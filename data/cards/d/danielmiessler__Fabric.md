# danielmiessler/Fabric

⭐ 45,017 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**组织众包 AI 提示词并以命令行调用的框架**

以命令行为主要界面的提示词组织框架：将按真实任务分类的提示词（Patterns）集中收集、版本化管理，用户可在任意工具中调用，也可直接用 fabric 命令对输入执行摘要、转录、评分等任务。支持多种 AI 服务商的原生与 OpenAI 兼容接入，提供 REST API 服务器、Docker 镜像、多语言界面，并通过 Go 源码或安装包分发。使用前需运行 --setup 配置各服务商的密钥。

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

- 按真实任务组织的 Patterns 提示词库，可作为命令直接调用
- 支持 OpenAI/Anthropic/Gemini 等原生接入与大量 OpenAI 兼容服务商
- 提供 REST API 服务器、Swagger 文档与 Docker 镜像
- 支持按 Pattern 配置模型映射与多语言设置提示

## 适用场景

- 提取 YouTube 视频和播客中最有价值的部分
- 把艰深的学术论文生成摘要
- 在命令行中对任意内容执行总结/评分/改写任务
- 集中管理自己常用的提示词并在不同工具间复用

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L251: ### Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 44730 --> 45038
    line [44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964, 44968, 44972, 44991, 45000, 45009, 45013]
```

2026-11-25 44,755 → 2026-12-24 45,013（+258）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c654d2d56b95` · [字段定义](../../DATASET.md)*
