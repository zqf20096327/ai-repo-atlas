# anton-abyzov/vskill

⭐ 48 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/anton-abyzov/vskill) · [官网](https://verified-skill.com) · 个人维护

**AI 技能的包管理器：扫描安全后再安装到多 agent 平台**

vskill 以 npm 包形式提供 AI 技能（SKILL.md）的安装、评测与发布流程：每次安装强制执行三层扫描（58 种模式 + 隐藏内容检查 → blocklist → LLM 意图分析），并支持版本锁定与 outdated 检查。Skill Studio 是本地工作台，提供技能编写、A/B 评测（盲评 LLM 评委）、跨模型对比与一键发布。此外提供 macOS/Windows/Linux 桌面应用（Tauri 2 封装），以及针对站点 WebMCP 工具的无交互审计命令。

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

- 安装前强制三层安全扫描（58 模式 + blocklist + LLM 意图），无 --skip-scan 选项
- Skill Studio 支持 A/B 评测与跨模型 sweep（含 Anthropic Batch API）
- 一个技能可安装到 53 个 agent 平台（Claude Code、Cursor、Copilot 等）
- vskill audit-webmcp 用 headless Chromium 枚举并评分页面注册的 WebMCP 工具

## 适用场景

- 安装第三方 AI 技能前先做安全扫描
- 验证一个技能是否真正提升模型表现（A/B 盲评）
- 把同一技能发布/安装到多个 agent 平台
- 审计网站注册的 WebMCP 工具是否存在注入类风险

## 场景标签

`模型评测` `网络安全` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The package manager for AI skills.
> L48: - **Reach** — one skill, 53 agents (Claude Code, Cursor, Copilot, Codex, Windsurf, Zed, Gemini CLI, Ollama, …).
> L63: - **Find skills** from the verified-skill.com registry with a `⌘⇧K` palette, install with consent + provenance.

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/vskill 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 46 --> 49
    line [47, 48, 47, 48, 48]
```

2026-11-19 47 → 2026-12-18 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a55d1e1af829` · [字段定义](../../DATASET.md)*
