# enmanuelmag/agent-harness-kit

⭐ 186 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/enmanuelmag/agent-harness-kit) · [官网](https://stack.cardor.dev/ahk) · 个人维护

**为编码 agent 提供项目指南、技能与任务记录的多代理脚手架工具**

AHK 是一个与 provider 无关的脚手架工具：在代码库中生成项目指南、四类角色定义（Engineer/Explorer/Consultant/Reviewer）、可复用技能与 MCP 服务器，用于运行结构化多代理工作流。Engineer 负责从调查到实现与验证的完整任务，高风险变更（认证、权限、破坏性迁移等）要求独立 Reviewer 审查。任务通过 SQLite 存储，动作与验证证据经 MCP 记录，提供 ahk doctor/health/check/status 等 CLI 命令。支持从 v3 升级与项目采纳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Claude Code、Codex CLI、Cursor、Grok Build、OpenCode 五类 provider 的角色与 MCP 配置生成
- 13 个具名技能（ahk-explore/ahk-implement/ahk-review 等）覆盖从提问到实现验证的流程
- 高风险变更强制独立审查，任务状态与动作经 MCP 记录到 SQLite
- 提供 ahk detect/adopt 用于无配置仓库的采纳与 provider 迁移预览

## 适用场景

- 在既有代码库中为编码 agent 建立项目指南与多代理协作规范
- 对认证、权限等高风险变更强制独立 reviewer 审查
- 在多个 agent 客户端之间迁移或共存同一套代理配置
- 用 ahk check 在 CI 中校验代理配置与技能一致性

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: Agent Harness Kit (AHK) gives coding agents a project guide, reusable skills and a record of what they changed and t
> L38: |Provider|Value for `--provider`|Agent files|MCP configuration|
> L40: |Claude Code|`claude-code`|`.claude/agents/`|`.mcp.json`|

## 星数曲线

```mermaid
xychart-beta
    title "enmanuelmag/agent-harness-kit 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 182 --> 188
    line [183, 184, 186, 187, 186, 186]
```

2026-11-25 183 → 2026-12-24 186（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dbf82051f1ac` · [字段定义](../../DATASET.md)*
