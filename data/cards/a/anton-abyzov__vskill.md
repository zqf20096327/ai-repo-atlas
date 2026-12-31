# anton-abyzov/vskill

⭐ 51 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/anton-abyzov/vskill) · [官网](https://verified-skill.com) · 个人维护

**跨 53 个 agent 平台的 AI skill 包管理器，安装前安全扫描**

以 npm CLI 与本地 Skill Studio 形式提供的 AI skill 包管理器：安装每个 skill 前强制运行三级扫描（68 模式与隐藏内容检查→blocklist→LLM 意图分析），不支持跳过扫描；提供 vskill.lock 记录 bundle SHA，update/outdated 据此校验。Skill Studio 支持 AI 辅助编写 SKILL.md、跨模型 A/B 评测（含本地 Ollama/LM Studio）、从注册表查找与一键发布。另提供 macOS/Windows/Linux 桌面应用（Tauri 2 封装同一 studio 运行时），macOS Apple Silicon 版已签名公证。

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

- 每次安装强制三级安全扫描（68 模式+隐藏内容→blocklist→LLM 意图），无 --skip-scan
- Skill Studio 支持跨模型 A/B 评测与盲评 LLM judge（EFFECTIVE/INEFFECTIVE 等）
- 一个 skill 可安装到 53 个 agent 平台（Claude Code、Cursor、Copilot 等）
- vskill.lock 记录 bundleSha，更新时全文件夹重扫描校验

## 适用场景

- 为 Claude Code 等多个 agent 平台统一安装和管理 skill
- 安装第三方 skill 前扫描其安全风险
- 评测某个 skill 是否真的改善模型输出
- 编写并发布自己的 skill 到注册表

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3:  The package manager for AI skills.
> L46: - **Trust** — every install runs a 3-tier scan (68 patterns + hidden-content checks → blocklist → LLM intent). No `
> L48: - **Reach** — one skill, 53 agents (Claude Code, Cursor, Copilot, Codex, Windsurf, Zed, Gemini CLI, Ollama, …).

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/vskill 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 46 --> 52
    line [47, 48, 47, 48, 49, 50, 51, 51]
```

2026-12-02 47 → 2026-12-31 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ffbea39e8dc0` · [字段定义](../../DATASET.md)*
