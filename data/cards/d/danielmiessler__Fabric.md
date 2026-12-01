# danielmiessler/Fabric

⭐ 44,807 · Go · MIT · 推送 2026-11-27 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**用众包 AI 提示词模式在命令行完成各类任务的框架**

Fabric 是一个用 AI 增强人类工作流的开源框架：将提示词组织为按真实任务分类的 Patterns（如视频摘要、论文总结、代码解释、写作等），用户可在 CLI、REST API 或自己偏好的工具中调用这些模式。支持大量 AI 供应商接入（原生集成与 OpenAI 兼容两类），提供按模式配置模型的映射、安装脚本、Homebrew/Winget 等包管理器渠道以及 Docker 镜像。以 Go 实现，配置经 fabric --setup 完成。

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

- 按真实任务组织的众包提示词集合（Patterns），可作 CLI 或 REST API 使用
- 原生集成十余个 AI 供应商，并支持数十个 OpenAI 兼容供应商
- 支持按模式配置模型（FABRIC_MODEL_PATTERN_NAME 环境变量）
- 多渠道安装：一键脚本、二进制、brew/winget/scoop、go install、Docker

## 适用场景

- 在命令行用现成模式总结 YouTube 视频与播客
- 接入自有 API key 的多家模型供应商统一调用
- 把自己常用的提示词集中管理并在不同工具间复用
- 团队内共享和版本化管理任务型提示词

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L251: ### Supported AI Providers
> L253: Fabric supports a wide range of AI providers:

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 44374 --> 44846
    line [44483, 44490, 44499, 44511, 44521, 44413, 44585, 44595, 44603, 44613, 44627, 44636, 44643, 44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44807]
```

2026-10-29 44,483 → 2026-12-01 44,807（+324）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `de3a37212316` · [字段定义](../../DATASET.md)*
