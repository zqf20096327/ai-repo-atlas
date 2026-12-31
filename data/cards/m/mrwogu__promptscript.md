# mrwogu/promptscript

⭐ 327 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mrwogu/promptscript) · [官网](https://getpromptscript.dev/) · 个人维护

**为团队统一编写并编译各 AI 编码工具的规则文件**

PromptScript 是一个开源编译器：用 `.prs` 源文件与 `promptscript.yaml` 定义指令、技能、agents、MCP 服务器、hooks 与策略，经继承/导入解析、语言与能力校验后，编译成 Claude Code、GitHub Copilot、Cursor 等 50 个目标工具各自的原生规则文件。提供 `prs` CLI（init/validate/compile/skills/explain），远程依赖以 lockfile 固定，支持企业到项目的分层组合，目标不支持的能力被省略而非近似。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份源文件编译为 50 个 AI 工具的原生规则文件
- @inherit/@use/@extend/@override 分层组合与确定性合并
- 远程技能与依赖以 lockfile 固定，支持离线 vendor 模式
- 模型别名统一映射到各目标工具的命名格式

## 适用场景

- 团队同时使用多个 AI 编码工具时统一维护规则源
- 平台团队通过继承向数百个仓库下发编码规范
- 在 CI 中校验 AI 规则变更并评审生成 diff
- 以版本化方式复用组织内的 agent skills

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L27: PromptScript is an open-source compiler for AI coding agent rules. `.prs` sources
> L30: compiler turns them into the native files each AI tool already knows: `CLAUDE.md` for Claude Code,
> L48: One source of truth, Git-native review, validation in CI, deterministic output. No runtime proxy

## 星数曲线

```mermaid
xychart-beta
    title "mrwogu/promptscript 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 323 --> 329
    line [324, 325, 326, 327, 326, 327, 326, 325, 327, 328, 327, 327]
```

2026-12-02 324 → 2026-12-31 327（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `65307bedf88e` · [字段定义](../../DATASET.md)*
