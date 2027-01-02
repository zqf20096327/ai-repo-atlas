# mrwogu/promptscript

⭐ 327 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mrwogu/promptscript) · [官网](https://getpromptscript.dev/) · 个人维护

**AI 编码助手规则的 prompt-as-code 编译器：一处源文件分发 50 种工具**

开源编译器，将 .prs 源文件（指令、标准、限制、技能、agent、MCP 配置、钩子、工作流）与 promptscript.yaml 配置编译为各 AI 编码工具的原生指令文件（如 CLAUDE.md、copilot-instructions.md、.cursor/rules），覆盖 50 个目标。提供继承/组合/覆盖机制、注入扫描与 CI 校验、Git 锁文件保证可复现构建、VS Code 编辑辅助，以及从既有指令文件（AGENTS.md、Ruler、rulesync 项目）迁移的命令。面向个人开发者与需向多仓库发布标准的平台团队。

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

- 单一源文件编译为 50 个 AI 编码工具的原生指令格式
- 提示注入扫描与 --strict 校验可接入 CI
- @inherit/@use/@extend/@override 分层组合，远程依赖锁定在 promptscript.lock
- 支持 Docker 运行、浏览器 playground 与 CLI（npm 全局安装）

## 适用场景

- 团队统一管理 Claude Code、Copilot、Cursor 等多工具的项目规则
- 平台团队通过继承与 Git 注册表向数百仓库下发编码标准
- 在 CI 中校验并审计 agent 指令变更
- 将既有指令文件迁移为可版本管理的源格式

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L27: PromptScript is an open-source compiler for AI coding agent rules. `.prs` sources
> L30: compiler turns them into the native files each AI tool already knows: `CLAUDE.md` for Claude Code,
> L61: One source of truth, Git-native review, validation in CI, deterministic output. No runtime proxy

## 星数曲线

```mermaid
xychart-beta
    title "mrwogu/promptscript 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 324 --> 329
    line [325, 326, 327, 326, 327, 326, 325, 327, 328, 327, 327]
```

2026-12-04 325 → 2027-01-02 327（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `760603f963b0` · [字段定义](../../DATASET.md)*
