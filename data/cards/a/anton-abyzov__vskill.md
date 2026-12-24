# anton-abyzov/vskill

⭐ 50 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anton-abyzov/vskill) · [官网](https://verified-skill.com) · 个人维护

**给 AI agent 平台安装技能的 CLI 包管理器，安装前先安全扫描**

以 npm 包形式分发的 AI 技能包管理器：安装技能前强制运行三层扫描（58 种模式与隐藏内容检查→黑名单→LLM 意图分析），并提供 SARIF v2.1.0 输出供 CI 使用。Skill Studio 提供本地 IDE，支持 AI 辅助生成技能、对 Claude/GPT/Llama/Gemini 及本地 Ollama/LM Studio 跑基准、A/B 盲评（EFFECTIVE/INEFFECTABLE 等分级）、跨模型批量测试与一键发布。覆盖 53 个 agent 平台，另提供 macOS/Windows/Linux Tauri 桌面应用与 WebMCP 工具审计子命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次安装强制三层安全扫描，无 --skip-scan 选项
- Skill Studio 支持 A/B 盲评与跨模型 sweep（支持 Anthropic Batch API）
- 同一技能可分发到 53 个 agent 平台（Claude Code、Cursor、Copilot 等）
- 提供 audit-webmcp 子命令，用 headless Chromium 发现并评分页面注册的 WebMCP 工具

## 适用场景

- 安装 AI 技能前检查注入或投毒内容
- 验证一个技能是否真的让模型表现变好
- 把同一技能发布到多个 agent 平台
- 审计网站的 WebMCP 工具注册情况

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  The package manager for AI skills.
> L48: - **Reach** — one skill, 53 agents (Claude Code, Cursor, Copilot, Codex, Windsurf, Zed, Gemini CLI, Ollama, …).
> L96: |**Agent platforms**|**53**|Claude Code, Cursor, Copilot, Windsurf, Codex, Gemini CLI, Zed, Ollama, LM Studio, …|

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/vskill 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-24"]
    y-axis "stars" 46 --> 50
    line [47, 48, 47, 48, 49, 49]
```

2026-11-25 47 → 2026-12-24 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `687ffba719e7` · [字段定义](../../DATASET.md)*
