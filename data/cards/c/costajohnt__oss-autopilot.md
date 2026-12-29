# costajohnt/oss-autopilot

⭐ 35 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/costajohnt/oss-autopilot) · [官网](https://github.com/costajohnt/oss-autopilot#readme) · 个人维护

**给开源贡献者的 AI 自动驾驶：跟踪 PR、回复维护者、发现 issue**

以 Claude Code 插件、MCP 服务器和独立 CLI 三种形态提供的开源贡献管理工具。核心流程：每日检查将你的开放 PR 按失败 CI、被要求修改、未回复评论、冲突等状态分类；issue 搜索按你的历史合并率、维护者活跃度、评审速度打分并过滤已认领条目；agent 起草回复或修复，需用户批准后才推送。维护者反馈被提炼为每仓库指南。要求 Node.js 22+ 与 GitHub CLI 或 GITHUB_TOKEN；Windows 未测试；无人值守模式带命令黑名单但非沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue 搜索基于个人历史与仓库健康度双重打分，并检测反 LLM 贡献政策
- MCP 服务器暴露 39 个工具、6 个资源、4 个提示；插件含 9 个斜杠命令与 9 个专用 agent
- 人工批准门控：未批准前不推送或发布任何内容
- 本地 Web 仪表盘仅绑定 loopback，支持 CLI --json 结构化输出

## 适用场景

- 管理我在多个开源仓库的开放 PR 并及时回复维护者
- 筛选最可能被合并的 issue 再动手
- 夜间无人值守准备修复分支，早上审查报告后决定提交

## 场景标签

`编码 Agent` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Find issues likely to get merged, keep your open PRs moving, and learn what each maintainer wants. A Claude Code pl
> L97:  The /oss daily check: you run /oss, the CLI fetches and classifies your open PRs, the plugin shows an action menu,
> L102: 4. Pick one. An agent reads the thread and the diff, then drafts a reply or prepares a fix.

## 星数曲线

```mermaid
xychart-beta
    title "costajohnt/oss-autopilot 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 29 --> 37
    line [30, 31, 33, 34, 35, 36, 35, 35]
```

2026-11-30 30 → 2026-12-29 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `40ffd81c079a` · [字段定义](../../DATASET.md)*
