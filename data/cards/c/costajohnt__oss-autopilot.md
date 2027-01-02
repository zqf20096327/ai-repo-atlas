# costajohnt/oss-autopilot

⭐ 35 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/costajohnt/oss-autopilot) · [官网](https://jcosta.tech/oss-autopilot/) · 个人维护

**帮开源贡献者筛选易合并 issue 并跟进 PR 的 Claude Code 插件/CLI**

面向向开源项目提交外部贡献的开发者：按贡献者历史、维护者活跃度、评审速度与合并率对候选 issue 打分，过滤已被认领或已有关联 PR 的条目；对已开 PR 做每日检查并分类（CI 失败、请求更改、未回复评论、冲突、等待维护者）；Agent 起草回复或修复，用户批准后才会推送。PR 合并后的评审反馈沉淀为按仓库的 guidelines。以 Claude Code 插件（9 个斜杠命令、9 个子代理）、MCP 服务器（39 工具/6 资源/4 提示）和独立 CLI 三种形式提供。无人值守模式带工具允许/拒绝清单，但非沙箱，会以本机凭据运行项目测试。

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

- issue 评分搜索：历史分 + 仓库健康分，识别不接受 AI 辅助贡献的仓库并排除
- 每日 PR 检查分类，Agent 起草回复/修复，需人工批准后才推送
- 三种形态：Claude Code 插件（9 命令/9 代理）、MCP 服务器（39 工具）、独立 CLI（支持 --json）
- 本地 Dashboard Web UI，仅绑定 loopback

## 适用场景

- 为开源贡献挑选更可能被合并的 issue
- 每天快速处理自己所有待审 PR 的回复与修复
- 积累各仓库维护者偏好的贡献指南

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Find issues likely to get merged, keep your open PRs moving, and learn what each maintainer wants. A Claude Code pl
> L12: Getting a PR merged as an outside contributor depends on more than the code: picking an issue the maintainers actua
> L27: - For the plugin: Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "costajohnt/oss-autopilot 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 29 --> 37
    line [30, 31, 33, 34, 35, 36, 35, 35]
```

2026-12-03 30 → 2027-01-02 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `50634bda099f` · [字段定义](../../DATASET.md)*
