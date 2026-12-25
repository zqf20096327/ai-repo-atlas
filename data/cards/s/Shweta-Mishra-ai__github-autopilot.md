# Shweta-Mishra-ai/github-autopilot

⭐ 24 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Shweta-Mishra-ai/github-autopilot) · 个人维护

**自托管 AI GitHub App：自动审查 PR、分诊 issue、监控仓库健康**

以 GitHub App 形式部署的代码审查机器人：在 issue/PR 评论中使用 27 个斜杠命令触发 AI 修复（/fix）、解释、重构、安全扫描、CI 失败分析、仓库健康评分等，同时提供 MCP server（9 个工具）供编辑器内调用。核心机制是隐私优先：可配置 LLM_LOCAL_ONLY=1 指向本地 Ollama，路由 fail-closed，云模式依赖 Groq 等 API key；运行需 Redis 队列，可在 Render 免费层部署。评论会披露所用的模型，低置信输出不予发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个斜杠命令覆盖修复、审查、安全扫描、健康评分
- LLM_LOCAL_ONLY=1 fail-closed，本地模式代码不出机器
- 内置 MCP server 与 Claude Code 插件，终端内即可审查 PR
- 夜间 eval 套件对植入 bug 打分，掉分自动开 issue

## 适用场景

- 让机器人在 PR 评论中自动给出审查与修复建议
- 私有仓库在本地硬件上运行审查，代码不出内网
- 通过 /health 与周报监控仓库健康与 token 用量
- 在 Cursor/Claude Code 等 MCP 编辑器中直接调用审查工具

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Reviews pull requests, fixes bugs, scans for secrets — from a comment, your terminal, or your editor.
> L28: |🔒 **Your code can stay on your hardware**|Point it at a local Ollama and set `LLM_LOCAL_ONLY=1`. The router then *
> L44: |Model|Groq, Gemini or OpenRouter|Ollama, on your machine|

## 星数曲线

```mermaid
xychart-beta
    title "Shweta-Mishra-ai/github-autopilot 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-26 24 → 2026-12-25 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `3d281df1cba4` · [字段定义](../../DATASET.md)*
