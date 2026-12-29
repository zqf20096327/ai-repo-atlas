# ao92265/claude-code-playbook

⭐ 13 · JavaScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/ao92265/claude-code-playbook) · 个人维护

**为 Claude Code 用户提供技能、钩子、模板与最佳实践手册**

镜像作者真实生产环境的 Claude Code 配置手册：包含 81 个技能（自定义 /command）、85 个钩子脚本（提交/构建/密钥/会话守卫）、12 个按技术栈划分的 CLAUDE.md 模板、78 篇指南、5 个带注解的示例会话与 24 条反模式。提供一行安装脚本一键部署技能与钩子，另含团队入职流程、多 Agent 编排（BMAD）介绍与运维脚本。面向在 TypeScript 等项目中日常使用 Claude Code 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 81 个可直接投入项目的自定义 /command 技能
- 85 个确定性钩子脚本，在提交前拦截错误
- 12 个技术栈 CLAUDE.md 模板与一行安装脚本
- 24 条反模式与提示工程模式决策树

## 适用场景

- 为新项目快速配置一套 Claude Code 规则与技能
- 用钩子在提交前强制执行测试与安全检查
- 团队按 2 小时入职流程统一 AI 编码规范
- 排查 Claude Code 会话失控或 API 中断问题

## 场景标签

`提示工程` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L11: *Battle-tested patterns from 900+ sessions across production TypeScript projects.*
> L92: |**docs/**|78 guides, patterns, configuration, architecture, enterprise, troubleshooting, plus News & Research with
> L107: curl -sL https://raw.githubusercontent.com/ao92265/claude-code-playbook/main/scripts/install.sh | bash

## 星数曲线

```mermaid
xychart-beta
    title "ao92265/claude-code-playbook 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f2de2b53b7cb` · [字段定义](../../DATASET.md)*
