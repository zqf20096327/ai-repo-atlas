# danielmiessler/Fabric

⭐ 44,892 · Go · MIT · 推送 2026-12-09 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**命令行 AI 提示词框架：组织众包 Patterns 完成任务**

Fabric 是一个开源框架，将 AI 提示词（称为 Patterns）按真实任务组织起来，供用户在各工具中调用，也可直接通过命令行使用。提供 Patterns 用于提取视频/播客要点、写文章、总结论文、生成社交媒体帖子等。安装方式包括一键脚本、Homebrew/AUR/Winget/Scoop 包管理器、二进制下载、源码编译（需 Go）与 Docker。支持 REST API 服务器、按 Pattern 映射模型、多语言 setup 提示（10 种语言），接入大量 AI 服务商，含本地模型后端。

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

- 按真实任务组织的众包提示词库（Patterns），可在命令行直接调用
- 接入数十家 AI 服务商，含 OpenAI 兼容接口与本地模型后端
- 提供 REST API 服务器与 Swagger/OpenAPI 文档
- 支持按 Pattern 环境变量映射模型与全 Pattern 命令别名

## 适用场景

- 用命令行快速总结 YouTube 视频、播客和学术论文
- 收集并版本化管理自己的常用 AI 提示词
- 通过统一 CLI 在多个 AI 服务商之间切换
- 搭建 REST API 将 Patterns 集成到自己的工作流

## 场景标签

`提示工程` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L251: ### Supported AI Providers

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 44586 --> 44919
    line [44613, 44627, 44636, 44643, 44647, 44656, 44660, 44668, 44683, 44689, 44739, 44755, 44769, 44778, 44788, 44798, 44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44892]
```

2026-11-12 44,613 → 2026-12-11 44,892（+279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5555a9ee47d1` · [字段定义](../../DATASET.md)*
