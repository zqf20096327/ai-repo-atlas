# syrokomskyi/forge

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/syrokomskyi/forge) · [官网](https://warpgogol.com) · 个人维护

**面向 AI 辅助开发项目的可移植治理层：规则随仓库走**

以仓库内文件（forge.yaml、AGENTS.md、RFC、ADR、skills）承载工程规则的控制层，与执行工作的 agent、模型、IDE 解耦。提供 RFC/ADR 工作流、命名校验、spec vendoring、43 个技能、会话审计与确定性验证门，可通过 CI 强制执行；兼容 Devin、Windsurf、Cursor、Claude Code、Codex CLI 等 agent 读取同一套项目契约。以 npm 包形式发布，含 CLI；运行环境要求 Node.js 24.x 与 pnpm，agent 需具备文件系统与命令执行权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则存于仓库文件，与 agent/模型/IDE 解耦，无按厂商的插件
- RFC/ADR 工作流与确定性验证门（Doctor、validators、gate probes）
- 会话审计检测绕过、阻塞欺骗与虚假完成声明
- 策略面的 SHA-256 digest 证明与 CI 外部强制执行

## 适用场景

- 用多个 AI agent 开发同一项目时保持规则与决策不丢失
- 在 CI 中对 agent 产出的变更做确定性验证门
- 为 agent 辅助的新项目按技术栈 profile 脚手架起步

## 场景标签

 · 领域:开发者工具/项目管理

## 证据(README 行号)

> L43: Forge stores engineering rules in portable repository files — `forge.yaml`, `AGENTS.md`, RFCs, skills. Compatible a
> L125: - A repository-native governance layer
> L151: - **43 skills** — the full idea → RFC → plan → implement → review → fix pipeline, grilling, preferences, skill aut

## 星数曲线

```mermaid
xychart-beta
    title "syrokomskyi/forge 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 15, 14, 14]
```

2026-12-23 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7774681ae270` · [字段定义](../../DATASET.md)*
