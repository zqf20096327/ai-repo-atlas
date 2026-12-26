# danielmiessler/Fabric

⭐ 45,025 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**面向命令行用户的 AI 提示词（Patterns）组织与调用框架**

Fabric 将 AI 提示词按真实任务组织为可复用的 Patterns（如提取视频要点、总结论文、生成社媒帖子等），用户可通过 CLI、REST API 或在自有工具中调用，并支持为单个 Pattern 映射指定模型（FABRIC_MODEL_PATTERN_NAME）。原生接入多家主流服务商，另支持大量 OpenAI 兼容后端；提供一键安装脚本、Homebrew/Winget/Scoop/AUR 包管理器、二进制下载、Go 源码安装与 Docker 镜像，配置经 fabric --setup 完成，界面文案含中文等多语言。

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

- 按任务组织的众包 Patterns 提示词库，可自定义 Pattern
- 原生接入 OpenAI/Anthropic/Gemini/Ollama/Bedrock 等多家服务商，另支持百余个 OpenAI 兼容后端
- 提供 CLI 与 REST API（Swagger 文档）两种使用方式
- 多渠道安装：脚本、包管理器、二进制、Go 源码、Docker

## 适用场景

- 在命令行中对 YouTube 视频/播客提取要点与摘要
- 总结学术论文或生成长文档的内容摘要
- 把提示词 Patterns 集成到自己的工作流和工具中
- 在多个 AI 服务商之间切换并按 Pattern 指定模型

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L253: Fabric supports a wide range of AI providers:
> L354: Run `fabric --setup` to configure your preferred provider(s), or use `fabric --listvendors` to see all available v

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5b3ff7c7f17f` · [字段定义](../../DATASET.md)*
