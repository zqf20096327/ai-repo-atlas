# dralgorhythm/claude-agentic-framework

⭐ 137 · Shell · 推送 2026-12-22 · [GitHub](https://github.com/dralgorhythm/claude-agentic-framework) · 个人维护

**为 Claude Code 项目提供质量门禁、安全钩子与调优 agent 的模板**

面向 Claude Code 项目的即插即用模板仓库：提供提交门禁（测试/lint/类型检查不通过拒绝提交）、秘密检测与危险命令防护等安全钩子、permissions.deny 权限规则、4 个按成本与能力分层的 worker agent（explorer/builder/reviewer/architect）、8 个跨 5 类别的库技能及 3 个预配置 MCP 服务器。支持两种安装路径：clone 源码完整落盘，或以 Claude Code 插件形式安装（缺权限规则与 rules 目录）。零依赖安装；技能目录遵循 Agent Skills 开放标准，可被 40+ 客户端读取。仓库当前未附带 LICENSE 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提交门禁：测试/linter/类型检查失败即拒绝 git commit
- 4 个按模型分层调优的 worker agent，分层写入各 agent frontmatter
- 安全钩子：秘密检测、受保护文件、push 阻断、危险命令告警
- 技能兼容 Agent Skills 开放标准（agentskills.io，40+ 客户端）

## 适用场景

- 为 Claude Code 项目加上提交前质量门禁与安全防护
- 用多个分层 worker agent 执行搜索、实现、评审、架构任务
- 在多个支持 Agent Skills 标准的客户端间复用同一套技能目录

## 场景标签

`Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: A drop-in template for Claude Code projects. Adds quality gates that block bad commits, safety hooks and permission 
> L9: Clone or copy the repo's files directly into your project. This is the only path that gives you everything: skills, 
> L63: `.claude/skills/` isn't a Claude-only format anymore. Agent Skills is an open standard now supported by 40+ Agent S

## 星数曲线

```mermaid
xychart-beta
    title "dralgorhythm/claude-agentic-framework 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-25"]
    y-axis "stars" 134 --> 138
    line [135, 136, 135, 136, 137, 137]
```

2026-11-26 135 → 2026-12-25 137（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `eacd2056a07f` · [字段定义](../../DATASET.md)*
