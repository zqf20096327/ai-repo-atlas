# danielmiessler/Fabric

⭐ 44,856 · Go · MIT · 推送 2026-12-04 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**面向个人与开发者的众包 AI 提示词组织与命令行框架**

用 Go 编写的开源框架，将 AI 提示词（Patterns）按真实任务组织，供用户在各工具中调用；命令行场景可直接用 fabric 作为接口，覆盖视频/播客要点提取、论文摘要、写作、代码解释等任务。提供一键安装脚本、Homebrew/Winget/Scoop/AUR 包、二进制下载与 Docker 镜像。通过原生集成与 OpenAI 兼容接口接入数十家模型提供商，支持按 Pattern 配置模型映射与 REST API。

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

- 按任务组织的众包提示词集合（Patterns），可作为 CLI 命令别名直接调用
- 原生接入 OpenAI、Anthropic、Gemini、Ollama、Bedrock 等提供商，另支持大量 OpenAI 兼容接口
- 多渠道安装：一键脚本、brew/winget/scoop/AUR、二进制、Docker、go install 源码
- 提供 REST API 与 Swagger 文档、按 Pattern 的模型映射（FABRIC_MODEL_PATTERN_NAME）

## 适用场景

- 在命令行中对 YouTube 视频、播客、论文生成摘要与要点
- 把自己常用提示词集中管理并在不同工具中复用
- 配置多家模型提供商并在不同 Pattern 间切换模型

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 
> L253: Fabric supports a wide range of AI providers:

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 44369 --> 44900
    line [44521, 44413, 44585, 44595, 44603, 44613, 44627, 44636, 44643, 44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856]
```

2026-11-02 44,521 → 2026-12-05 44,856（+335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3febffdeb6e5` · [字段定义](../../DATASET.md)*
