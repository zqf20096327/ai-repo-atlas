# mrwogu/promptscript

⭐ 327 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mrwogu/promptscript) · [官网](https://getpromptscript.dev/) · 个人维护

**企业 AI 编码助手的 Prompt-as-Code 编译器与规则管理工具**

PromptScript 是一个针对 AI 编码代理规则的开源编译器：用 .prs 源文件定义指令、项目规范、限制、技能、代理、MCP 服务器、钩子与工作流，通过 promptscript.yaml 配置目标平台与策略，编译出各工具原生文件（如 CLAUDE.md、copilot-instructions.md、.cursor/rules 等 50+ 目标）。支持继承/组合（@inherit/@use/@extend/@override）、CI 校验、确定性输出、lockfile 固定远程依赖与 vendor 离线模式。面向个人开发者到平台团队的多仓库标准分发场景。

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

- 单一 .prs 源编译为 50+ AI 工具的原生规则文件
- @inherit/@use/@extend/@override 分层组合与确定性合并
- 远程依赖以 lockfile 固定 commit 与完整性数据，支持离线 vendor 模式
- 模型名别名映射（如 opus 写成各目标所需名称）

## 适用场景

- 团队在多个 AI 编码工具间维护同一份规则而不漂移
- 平台团队通过继承层向数百个仓库分发组织标准
- 在 CI 中校验并评审代理规则的变更 diff
- 版本化导入和共享 skills（如安全审查技能包）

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ba5348c884a1` · [字段定义](../../DATASET.md)*
