# avihaymenahem/claude-workflow

⭐ 5 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/avihaymenahem/claude-workflow) · 个人维护

**让 Claude Code 以小型软件团队流程运行的工作流套件**

一组可直接复制进项目的 Claude Code 技能、代理、钩子与模板：请求经 intake 分诊（23 种工作流、tier 分级、SEV 严重度），由 lead 会话规划并向三类代理（implementer/reviewer/evaluator）派发角色帽任务，代码由未参与编写的只读代理复审，守卫钩子拦截危险命令，owner 在多个门控点审批提交与部署。项目无关，需手动合并模板并填写 project-profile.md。依赖 Claude Code CLI 与 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 种带类型命令的工作流，intake 自动路由并分级
- 独立只读 reviewer 代理强制交叉复审，最多两轮修复
- Node 守卫钩子默认拒绝强推、读 .env、删库等高危操作
- owner 门控：提交、部署与对外消息均需 owner 发送

## 适用场景

- 给 Claude Code 的日常编码会话加上复审与检查流程
- 团队希望危险命令与部署有审批门控
- 按工作流组织功能开发、热修、安全审计等请求

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: claude-workflow is a drop-in kit of skills, agents, hooks and templates for Claude Code. With it, Claude stops being
> L40: - **Intake** (`/intake`) is the front door. It screens each request for safety first: a leaked secret, exposed pers
> L107: Requirements: Claude Code (CLI, desktop app or IDE extension), Node.js 22 or newer for the hooks and their tests, 

## 星数曲线

```mermaid
xychart-beta
    title "avihaymenahem/claude-workflow 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-22"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-14 4 → 2026-12-22 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `79d124d5b710` · [字段定义](../../DATASET.md)*
