# costajohnt/oss-autopilot

⭐ 35 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/costajohnt/oss-autopilot) · [官网](https://github.com/costajohnt/oss-autopilot#readme) · 个人维护

**面向开源贡献者的 PR/issue 管理 autopilot：Claude Code 插件+MCP+CLI**

为开源项目外部贡献者提供三形态工具：Claude Code 插件、MCP 服务器（39 工具/6 资源/4 prompts，可接 Cursor、Claude Desktop 等 MCP 客户端）和独立 CLI。功能包括按历史合并率、维护者活跃度与 review 速度对 issue 打分筛选，对打开的 PR 按失败 CI、待回复评论、冲突等分类，agent 起草回复/修复但须经用户批准才推送，另有本地 dashboard、overnight 模式与 per-repo 贡献偏好学习。要求 Node.js 22+、gh CLI 或 GITHUB_TOKEN；跳过声明不接受 AI 辅助贡献的仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue 搜索按用户历史、维护者活跃度、review 速度与合并率打分
- 39 个 MCP 工具 + 9 个 slash 命令 + 9 个专职 agent
- agent 起草回复/修复，用户批准后才推送或发布
- overnight 无人值守模式带命令 deny list 与威胁模型说明

## 适用场景

- 跟踪自己在多个开源仓库的 open PR 并及时回复维护者
- 筛选最有可能被合并的 issue 作为下一个贡献目标
- 无人值守时段本地准备 fix 分支并生成晨报
- 无 Claude Code 时用 CLI/MCP 客户端完成同样的检查流程

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Find issues likely to get merged, keep your open PRs moving, and learn what each maintainer wants. A Claude Code pl
> L67: The MCP server exposes 39 tools, 6 resources, and 4 prompts. `@latest` means you get new releases automatically; pi
> L102: 4. Pick one. An agent reads the thread and the diff, then drafts a reply or prepares a fix.

## 星数曲线

```mermaid
xychart-beta
    title "costajohnt/oss-autopilot 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-21"]
    y-axis "stars" 29 --> 36
    line [30, 31, 33, 34, 35, 35]
```

2026-11-22 30 → 2026-12-21 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4f2f140379b5` · [字段定义](../../DATASET.md)*
