# mrwogu/promptscript

⭐ 325 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mrwogu/promptscript) · [官网](https://getpromptscript.dev/) · 个人维护

**为团队统一编写并编译 AI 编码助手规则的命令行编译器**

开源编译器：以 `.prs` 源文件定义指令、标准、技能、agents、MCP 配置、hooks 与策略，通过 `prs compile` 确定性生成 Claude Code、GitHub Copilot、Cursor 等 50 余个工具的原生规则文件，解决各工具规则文件格式与路径不一、多处维护漂移的问题。支持继承与组合（@inherit/@use/@override）、lockfile 锁定远程依赖、CI 校验、模型别名映射、Docker 运行与浏览器 playground。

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

- 单一 `.prs` 源编译为各 AI 工具原生规则文件（CLAUDE.md、copilot-instructions.md、.cursor/rules 等）
- 继承与组合机制（@inherit/@use/@extend/@override）支持组织分层下发标准
- 远程依赖以 lockfile 固定 commit 与完整性数据，支持离线 vendor 模式
- 模型别名映射：一次命名，按目标工具写出其期望的模型名

## 适用场景

- 团队同时使用多个 AI 编码工具时避免规则文件多处维护与漂移
- 平台团队通过继承将组织标准下发到数百个仓库
- 在 CI 中校验并评审 AI 规则变更的 diff

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L27: PromptScript is an open-source compiler for AI coding agent rules. `.prs` sources
> L30: compiler turns them into the native files each AI tool already knows: `CLAUDE.md` for Claude Code,
> L48: One source of truth, Git-native review, validation in CI, deterministic output. No runtime proxy

## 星数曲线

```mermaid
xychart-beta
    title "mrwogu/promptscript 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 323 --> 328
    line [324, 325, 326, 327, 326, 327, 326, 325, 325]
```

2026-11-24 324 → 2026-12-23 325（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b2781878fcea` · [字段定义](../../DATASET.md)*
