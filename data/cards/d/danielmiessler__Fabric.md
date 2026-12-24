# danielmiessler/Fabric

⭐ 45,013 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**面向命令行用户的 AI 提示词组织与调用框架**

开源 Go 框架，将众包收集的提示词（Patterns）按真实任务组织，供用户在各工具中复用，也可直接作为命令行界面调用。支持 YouTube/播客内容提取、论文摘要、写作、代码解释等场景模式。提供 REST API 与 Swagger 文档，支持 10 种语言的设置界面国际化，可通过环境变量按 Pattern 映射不同模型。安装方式覆盖一键脚本、二进制包、Homebrew/AUR/Winget/Scoop 与源码编译。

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

- 按真实世界任务组织的 Patterns 提示词集合，支持自定义 Pattern
- 支持 OpenAI 兼容协议的数十家提供商及 Ollama 本地模型
- 提供 REST API 与 Swagger 交互式文档
- 支持 --transcribe-file 等语音转写参数与 OpenAI speech-to-text

## 适用场景

- 在命令行中直接调用整理好的提示词完成任务
- 把 YouTube 视频和播客提取成要点摘要
- 集中管理和版本化自己常用的一批 AI 提示词
- 通过 REST API 在自有应用中调用提示词能力

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L262: - Ollama (local models)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `98d0223e9714` · [字段定义](../../DATASET.md)*
