# zakelfassi/skills-driven-development

⭐ 18 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/zakelfassi/skills-driven-development) · [官网](https://skdd.dev) · 个人维护

**给 AI agent 的可复用技能方法论与 CLI：创建、演进、共享技能**

SkDD 是一套让 AI agent 在工作过程中创建、演进并共享可复用技能（SKILL.md 文件）的方法论，附 TypeScript CLI 工具。核心机制：单一 skills/ 目录存放技能，通过 symlink/复制镜像到各 agent 工具的目录；支持全局技能库（~/.skdd）、跨机器 git 同步、MCP 服务器配置分发，以及社区技能库 SkDD Commons 的按需安装与上游推送。要求 Node ≥ 20，兼容 Agent Skills 开放规范并在此基础上增加生命周期管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 提供 init/forge/link/doctor/validate/mcp/hub 等子命令
- 单一 skills/ 目录经镜像路径支持 14 种 agent 工具
- 全局技能库支持跨机器 git 同步与确定性 registry 再生成
- MCP 配置分发覆盖 7 个宿主，支持环境变量占位与 host 白名单

## 适用场景

- 让 AI agent 在重复任务中沉淀可复用的技能文件
- 在多个 agent 工具之间共享同一份技能库而不产生重复
- 跨多台机器同步团队/个人的 agent 技能与 MCP 配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Skills-Driven Development (SkDD)** is a methodology where AI agents **create, evolve, and share reusable skills**
> L104: **`skdd mcp sync`** writes your `~/.skdd/mcp.json` to all installed harness configs using merge-not-overwrite adap
> L120: SkDD works in any harness that understands the Agent Skills spec. Skills live in a single canonical `skills/` dire

## 星数曲线

```mermaid
xychart-beta
    title "zakelfassi/skills-driven-development 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-25 18 → 2026-12-24 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9c9ff58ad11c` · [字段定义](../../DATASET.md)*
