# danielmiessler/Fabric

⭐ 44,945 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**命令行 AI 提示词框架：组织众包 Patterns 供多工具使用**

开源 AI 增强框架，核心是把提示词组织为按真实任务分类的 Patterns，供用户在命令行及自建接口（如 REST API、GUI）中调用，覆盖摘要视频/播客、撰写文章、解释代码、生成社交媒体帖子等任务。以 Go 实现，提供 curl 脚本、brew/winget/scoop、二进制、源码与 Docker 多种安装方式。支持数十家 AI 服务商接入（原生集成与 OpenAI 兼容后端），并提供按 Pattern 配置模型映射、多语言安装提示等机制。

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

- 按任务组织的众包 Patterns 集合，可自建 Pattern
- 支持原生集成与 OpenAI 兼容两类共数十家服务商后端
- 提供 CLI、REST API 与 Docker 镜像（kayvan/fabric）多种运行方式
- 支持环境变量实现按 Pattern 的模型映射（FABRIC_MODEL_PATTERN_NAME）

## 适用场景

- 在命令行用固定 Prompt 批量摘要 YouTube 视频和播客
- 把常用的 AI 提示词集中管理并在不同工具间复用
- 接入自有 API key 的多家模型服务商完成任务
- 通过 REST API 把 Patterns 集成到自己的应用里

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L253: Fabric supports a wide range of AI providers:

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 44628 --> 44973
    line [44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945]
```

2026-11-18 44,656 → 2026-12-17 44,945（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `565fe06ca854` · [字段定义](../../DATASET.md)*
