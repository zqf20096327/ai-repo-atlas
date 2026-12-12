# danielmiessler/Fabric

⭐ 44,905 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**用众包 AI 提示词模式解决具体任务的命令行框架**

开源框架，将 AI 提示词组织为按真实任务分类的 Patterns（如总结视频/播客、摘要论文、改写文档等），供用户在各工具中复用；命令行用户可直接以 Fabric 为交互界面，另提供 REST API 与 Swagger 文档。以 Go 实现，支持跨平台二进制、Homebrew/Winget/Scoop/AUR 安装与 Docker 镜像；通过插件接入数十家 AI 供应商，支持按 Pattern 配置模型映射与全量 Pattern 别名。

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

- 按真实任务组织的众包提示词库（Patterns），支持自定义 Pattern
- 内置 REST API 与 Swagger 交互文档
- 支持数十家 AI 供应商接入，含本地运行时与 OpenAI 兼容路由
- 支持 --transcribe-file 语音转录与按 Pattern 的模型映射

## 适用场景

- 把常用的提示词集中管理并在命令行直接调用
- 提取 YouTube 视频与播客的核心内容
- 总结晦涩的学术论文
- 为不同 Pattern 指定不同的供应商与模型

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L251: ### Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 44600 --> 44925
    line [44627, 44636, 44643, 44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898]
```

2026-11-13 44,627 → 2026-12-12 44,898（+271）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b291225a9a87` · [字段定义](../../DATASET.md)*
