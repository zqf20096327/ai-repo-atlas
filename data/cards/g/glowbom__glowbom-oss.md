# glowbom/glowbom-oss

⭐ 164 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/glowbom/glowbom-oss) · [官网](https://glowbom.com) · 组织维护

**手机/Vision Pro 控制多个编码 agent 并行构建本地项目**

面向本地项目的编码 agent 编排工具：在浏览器发起构建，并通过手机或 Apple Vision Pro 在同一项目文件夹中给不同 agent 分派任务，每个构建保留各自的提示词、进度与结果。提供 Tasks 共享任务列表，agent 可领取任务、提交成果、互发消息并交接子任务。内置支持 Claude Code、Codex、OpenCode、Grok Build 等 agent，另经 ACP 协议接入 Cline、Goose、Hermes、Kilo、OpenClaw。通过 shell 脚本安装 CLI，依赖 Go 与 Bun，agent 使用用户已有的订阅或 API key 登录。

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

- 浏览器与手机/Apple Vision Pro 控制同一项目的多 agent 构建
- Tasks 共享任务列表：agent 领取任务、互发消息、交接子任务
- 经 ACP 协议接入 Cline/Goose/Hermes/Kilo/OpenClaw
- 支持本地 Ollama 或 OpenAI 兼容模型服务器

## 适用场景

- 在手机上给本地项目里的多个编码 agent 分派任务
- 让不同 agent 协作完成同一项目的子任务交接
- 用本地 Ollama 模型驱动 OpenCode 在项目文件夹内工作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A simple coding agent orchestrator for your phone and Vision Pro.
> L13: Glowbom OSS is a simple agent orchestrator for local projects. Start one build in your browser, then give a differe
> L17: Glowbom Tasks gives coding agents a shared task list for the current project. From the command line, any connected 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b22f750038fd` · [字段定义](../../DATASET.md)*
