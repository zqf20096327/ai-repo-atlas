# danielmiessler/Fabric

⭐ 44,870 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**用众包 AI 提示词（Patterns）组织与调用 AI 的命令行框架**

Fabric 是一个开源框架，将 AI 提示词按真实任务组织为可复用的 Patterns，用户可创建、收集并在自己喜欢的工具中调用这些提示；命令行用户可直接以 fabric 作为接口。安装方式覆盖一键脚本、二进制包、Homebrew/AUR/Winget/Scoop、Go 源码与 Docker。原生接入 OpenAI、Anthropic、Gemini、Ollama、Azure OpenAI、Bedrock、Vertex AI、LM Studio 等提供商，另支持大量 OpenAI 兼容后端；支持按 Pattern 配置模型、REST API 与 Swagger 文档。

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

- 按真实任务组织众包提示词 Patterns，可自定义并别名化调用
- 原生接入 Ollama、LM Studio 等本地模型及多家云端提供商
- 提供 REST API 与 Swagger/OpenAPI 交互式文档
- 安装途径多样：一键脚本、brew/winget/scoop、go install、Docker

## 适用场景

- 把常用的总结、写作、代码解释提示词集中管理并在命令行调用
- 提取 YouTube 视频与播客的要点
- 总结学术论文与冗长内容
- 通过 OpenAI speech-to-text 转录音视频文件

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L253: Fabric supports a wide range of AI providers:

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 44557 --> 44898
    line [44585, 44595, 44603, 44613, 44627, 44636, 44643, 44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44870]
```

2026-11-08 44,585 → 2026-12-08 44,870（+285）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d3662c2a21d4` · [字段定义](../../DATASET.md)*
