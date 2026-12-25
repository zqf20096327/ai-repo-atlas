# Shweta-Mishra-ai/github-autopilot

⭐ 24 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Shweta-Mishra-ai/github-autopilot) · 个人维护

**自托管的 AI GitHub App：自动审查 PR、修复 bug、分诊 issue**

以 GitHub App 形式部署的代码审查机器人，提供 27 个斜杠命令（/fix、/security、/health 等）与 9 个 MCP 工具，覆盖 PR 审查、bug 修复、密钥扫描、CI 失败分析、仓库健康评分与 issue 摘要等场景。核心机制是本地化部署选项：通过 LLM_LOCAL_ONLY=1 指向本地 Ollama 且 fail closed，代码不出本机；带 Redis webhook 队列、熔断器、运维仪表盘与 /setup/doctor 自检端点；夜间 eval 套件对已知 bug 打分，每条评论披露所用模型。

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

- LLM_LOCAL_ONLY=1 fail-closed 保证：本地模型不可达时报错而非回退云 API
- 内置 MCP server 与 Claude Code 插件，可在终端/编辑器中调用
- 27 个斜杠命令与 9 个 MCP 工具，覆盖审查/修复/安全/健康检查
- 夜间 eval 套件实测质量并在分数下降时开 issue

## 适用场景

- 让 PR 审查自动化且代码不出自建基础设施
- 在 GitHub issue 评论中触发 bug 修复与安全扫描
- 低成本（Render 免费层 + Groq 免费 key 或纯本地）维护开源仓库

## 场景标签

`代码审查` `编码 Agent` `网络安全` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `901f237e23bb` · [字段定义](../../DATASET.md)*
