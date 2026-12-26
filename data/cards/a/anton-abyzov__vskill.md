# anton-abyzov/vskill

⭐ 50 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/anton-abyzov/vskill) · [官网](https://verified-skill.com) · 个人维护

**AI 技能的包管理器：安装前扫描、评测、跨 53 个 agent 平台分发**

以 npm 分发的 AI 技能（SKILL.md）包管理器与本地工作台：安装前对技能文件夹逐文件运行三级扫描（68 个模式 + 隐藏内容检查 → blocklist → LLM 意图判定），输出 SARIF 供 CI 使用；用 bundle SHA 记录在 lock 文件中防止部分更新。Skill Studio 提供技能编写、A/B 评测、跨模型对比与一键发布到 verified-skill.com 注册表。支持 53 个 agent 平台安装；macOS/Windows/Linux 提供签名桌面版（Tauri 封装同一 runtime）。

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

- 每次安装强制三级安全扫描，无 --skip-scan，高危发现默认拒绝安装
- Skill Studio 支持 A/B 盲评（LLM judge 给出 EFFECTIVE/…/DEGRADING 分级）与跨模型 sweep
- 一个技能安装到 53 个 agent 平台（Claude Code、Cursor、Copilot、Windsurf 等）
- vskill.lock 记录 bundleSha（SHA-256）追踪技能文件夹任意文件变更

## 适用场景

- 安装第三方 AI 技能前先扫描恶意内容与安全缺陷
- 用 A/B 评测验证某个技能是否真的改善模型输出
- 把同一技能批量分发到团队使用的多个 agent 平台

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3:  The package manager for AI skills.
> L46: - **Trust** — every install runs a 3-tier scan (68 patterns + hidden-content checks → blocklist → LLM intent). No `
> L48: - **Reach** — one skill, 53 agents (Claude Code, Cursor, Copilot, Codex, Windsurf, Zed, Gemini CLI, Ollama, …).

## 星数曲线

```mermaid
xychart-beta
    title "anton-abyzov/vskill 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 46 --> 51
    line [47, 48, 47, 48, 49, 50, 50]
```

2026-11-27 47 → 2026-12-26 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a426b555a89c` · [字段定义](../../DATASET.md)*
