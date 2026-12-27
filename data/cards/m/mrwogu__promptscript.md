# mrwogu/promptscript

⭐ 328 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/mrwogu/promptscript) · [官网](https://getpromptscript.dev/) · 个人维护

**为团队统一管理各 AI 编码助手规则文件的编译器**

开源的 AI 编码代理规则编译器：用户用 .prs 源文件定义指令、标准、限制、技能、代理、MCP 服务器、hooks 与工作流，经 promptscript.yaml 配置目标后，编译为各工具的原生文件（如 CLAUDE.md、copilot-instructions.md、.cursor/rules 等约 50 个目标）。支持继承与多层组合、远程依赖 lockfile 锁定、CI 校验、模型别名按目标转换、离线 vendor 模式。以 npm CLI、Docker 镜像与浏览器 playground 提供。面向从个人开发者到需向大量仓库统一推送标准的平台团队。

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

- 一次定义，编译为各 AI 工具的原生规则文件（约 50 个目标）
- @inherit/@use/@extend/@override 的分层组合与确定性合并
- 远程技能与导入在 promptscript.lock 中按 commit 与完整性数据锁定
- 模型别名按目标写出对应名称，无法支持时给出警告而非写入无效值

## 适用场景

- 团队同时使用多个 AI 编码工具时避免规则文件副本漂移
- 平台团队通过继承与 Git 注册表向数百个仓库推送统一标准
- 在 CI 中校验 agent 规则变更并通过 PR 审查生成差异
- 离线/气隙环境下构建 agent 技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L27: PromptScript is an open-source compiler for AI coding agent rules. `.prs` sources
> L30: compiler turns them into the native files each AI tool already knows: `CLAUDE.md` for Claude Code,
> L48: One source of truth, Git-native review, validation in CI, deterministic output. No runtime proxy

## 星数曲线

```mermaid
xychart-beta
    title "mrwogu/promptscript 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 323 --> 328
    line [324, 325, 326, 327, 326, 327, 326, 325, 327, 327]
```

2026-11-28 324 → 2026-12-27 327（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a29e4fdadfd2` · [字段定义](../../DATASET.md)*
