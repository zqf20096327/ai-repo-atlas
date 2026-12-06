# glowbom/glowbom-oss

⭐ 164 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/glowbom/glowbom-oss) · [官网](https://glowbom.com) · 组织维护

**手机/Vision Pro 远程操控多编码 agent 的编排器**

本地编码 agent 编排器：在浏览器启动一个构建，再从手机或 Apple Vision Pro 给同一项目文件夹里的不同 agent 分派任务，每个构建保留各自的提示、进度与结果。内置支持 Claude Code、Codex CLI、OpenCode、Grok Build 四个 agent 的登录接入，并通过 Agent Client Protocol (ACP) 接入 Cline、Goose、Hermes、Kilo、OpenClaw 等；可经 OpenCode 使用 Ollama 本地模型或 OpenAI 兼容服务器。本仓库为 OSS 版，另有关闭源码的 Glowbom Desktop。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器与手机/Vision Pro 并行操控同一项目的多个构建
- 内置 Claude Code、Codex CLI、OpenCode、Grok Build 接入
- 经 ACP 协议接入 Cline、Goose、Hermes、Kilo、OpenClaw
- 支持 Ollama 本地模型与 OpenAI 兼容服务器

## 适用场景

- 在手机上远程查看和推进电脑上运行的编码任务
- 同一项目里让不同 agent 并行处理不同改动
- 用本地 Ollama 模型驱动 OpenCode 完成构建

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A simple coding agent orchestrator for your phone and Vision Pro.
> L13: Glowbom OSS is a simple agent orchestrator for local projects. Start one build in your browser, then give a differe

## 星数曲线

```mermaid
xychart-beta
    title "glowbom/glowbom-oss 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 161 --> 165
    line [164, 162, 163, 164, 164]
```

2026-11-06 164 → 2026-12-06 164（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ce45f75150f2` · [字段定义](../../DATASET.md)*
