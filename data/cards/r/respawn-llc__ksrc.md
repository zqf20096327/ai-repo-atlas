# respawn-llc/ksrc

⭐ 97 · Go · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/respawn-llc/ksrc) · 组织维护

**让 AI agent 用两条命令检索读取 Gradle 第三方依赖源码的 CLI 工具**

面向在 Gradle 项目中工作的 AI agent 的命令行工具：将原先需要下载、定位、解包、ripgrep 源码 jar 的十余步操作压缩为 search/cat 两条命令，减少 token 消耗。支持 search 检索、cat 读取、deps 列依赖等工具，提供 Homebrew 与安装脚本两种安装方式，并附 Claude Code 插件、Codex 插件、MCP stdio 服务器及 AGENTS.md 提示词，供多种 agent 接入。支持 KMP 目标过滤、Android SDK 源码检索与 GRADLE_USER_HOME 覆盖。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- search/cat 等 CLI 命令直接检索与读取依赖源码 jar 内容
- 提供 Claude Code 插件、Codex 插件、MCP stdio 服务器三种接入方式
- 支持 KMP targets 过滤与 Android SDK 平台源码检索
- Homebrew 安装可自动更新

## 适用场景

- 让 agent 快速查看第三方 Kotlin/Java 库的函数签名与实现
- 在 monorepo 或大型模块化项目中按 artifact/subproject 缩小源码检索范围
- 检索 Android SDK 平台源码辅助开发

## 场景标签

 · 领域:开发工具/AI agent 基础设施

## 证据(README 行号)

> L9: It's a CLI utility to enable efficient dependency source search for AI agents working with Gradle projects.
> L59: ### MCP (Model Context Protocol)

## 星数曲线

```mermaid
xychart-beta
    title "respawn-llc/ksrc 星数(近 10 点)"
    x-axis ["2026-11-16", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15"]
    y-axis "stars" 90 --> 98
    line [91, 92, 93, 94, 95, 96, 97, 96, 97, 97]
```

2026-11-16 91 → 2026-12-15 97（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c94f8610bdc2` · [字段定义](../../DATASET.md)*
