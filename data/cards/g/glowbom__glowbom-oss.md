# glowbom/glowbom-oss

⭐ 164 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/glowbom/glowbom-oss) · [官网](https://glowbom.com) · 组织维护

**在手机/Vision Pro 上编排多个编码 agent 的本地构建调度器**

面向本地项目的编码 agent 编排器：通过浏览器、手机或 Apple Vision Pro 启动并跟踪构建，同一项目文件夹内可并发给不同 agent 分派任务，每个构建保留各自的提示、进度与结果。内置支持 Claude Code、Codex CLI、OpenCode、Grok Build，并通过 Agent Client Protocol（ACP）接入 Cline、Goose、Hermes、Kilo、OpenClaw 等外部 agent。需安装 Go 与 Bun，用 curl 脚本安装；agent 复用用户已有的编码订阅或 API key 登录，也可连接 Ollama 或 OpenAI 兼容的本地模型服务器。桌面版 Mac 应用为闭源独立产品。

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

- 手机或 Vision Pro 远程控制本地项目上的并发 agent 构建
- 经 ACP 接入 Cline/Goose/Hermes/Kilo/OpenClaw 等外部 agent
- 支持 Ollama 或 OpenAI 兼容服务器作为模型后端
- 复用已有编码订阅登录，可无 Glowbom 账户本地运行

## 适用场景

- 用手机给同一项目里的多个编码 agent 分派不同任务
- 并发启动多个构建并分别回看提示与结果
- 把本地 Ollama 模型接入 OpenCode 做 agent 构建

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A simple coding agent orchestrator for your phone and Vision Pro.
> L13: Glowbom OSS is a simple agent orchestrator for local projects. Start one build in your browser, then give a differe

## 星数曲线

```mermaid
xychart-beta
    title "glowbom/glowbom-oss 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 161 --> 165
    line [164, 162, 163, 164, 164]
```

2026-11-07 164 → 2026-12-07 164（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0fd86a6766f0` · [字段定义](../../DATASET.md)*
