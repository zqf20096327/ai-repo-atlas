# danielmiessler/Fabric

⭐ 44,898 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**组织和复用 AI 提示词的命令行框架，让用户在各工具中调用**

开源 AI 增强框架，将提示词组织为按真实任务分类的 Patterns，供用户在不同工具中收集、创建与调用；命令行用户可直接以 fabric 为接口，还提供 REST API 与 Swagger 文档。支持多种 AI 提供商接入（原生集成与 OpenAI 兼容路由），可按 Pattern 配置模型映射，并为所有 Patterns 生成 shell 别名。MIT 许可，提供跨平台安装脚本、二进制包、包管理器、Go 源码安装及 Docker 镜像。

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

- 按真实任务组织众包提示词 Patterns，可在任意工具中使用
- 命令行接口与 REST API 双入口，附 Swagger 交互文档
- 原生接入多家提供商，另支持大量 OpenAI 兼容路由
- 支持按 Pattern 用环境变量映射不同模型

## 适用场景

- 把常用的 AI 提示词集中管理并在不同工具间复用
- 在终端直接对文本/视频/论文执行摘要、提取、评分等任务
- 企业内通过 Azure AI 网关或 Microsoft 365 Copilot 接入组织数据
- 为不同 Pattern 指定不同模型并生成快捷别名命令

## 场景标签

 · 领域:AI 基础设施/提示词框架

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e4a34156bd2b` · [字段定义](../../DATASET.md)*
