# dralgorhythm/claude-agentic-framework

⭐ 137 · Shell · 推送 2026-12-22 · [GitHub](https://github.com/dralgorhythm/claude-agentic-framework) · 个人维护

**Claude Code 项目即插即用的多智能体工作流模板**

以模板形式为 Claude Code 项目提供协作式多 agent 编排、专项工作流技能、可复用库技能与安全钩子，通过一条安装命令完成配置。提供两种接入方式：克隆仓库全量复制（含权限规则与 rules 目录）或以 plugin 形式在会话内安装（不含 deny 权限层与 rules 文件）。包含 12 个斜杠命令技能、5 类 worker agent、9 个库技能、5 种安全钩子及 4 个预配置 MCP 服务器；仓库零依赖，且当前无 LICENSE 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- swarm 编排：3-6 个 explorer 规划、8 个并行 builder 执行、按风险分级的并行评审
- 12 个工作流技能均设 disable-model-invocation，仅用户斜杠调用可触发
- 安全钩子覆盖密钥检测、受保护文件、push 阻断、危险命令告警与文件锁
- 技能目录遵循 agentskills.io 开放标准，可被 40+ 客户端读取

## 适用场景

- 在 Claude Code 项目中引入多 agent 规划-执行-评审流程
- 为 AI 生成的代码变更强制套上质量门与多视角评审
- 通过预配置钩子防止密钥泄漏与破坏性命令

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A drop-in template for Claude Code projects. Adds coordinated multi-agent swarms, specialized workflow skills, a lea
> L62: `.claude/skills/` isn't a Claude-only format anymore. Agent Skills is an open standard now supported by 40+ Agent S

## 星数曲线

```mermaid
xychart-beta
    title "dralgorhythm/claude-agentic-framework 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-23"]
    y-axis "stars" 134 --> 138
    line [135, 136, 135, 136, 137, 137]
```

2026-11-24 135 → 2026-12-23 137（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `647b4053bb6c` · [字段定义](../../DATASET.md)*
