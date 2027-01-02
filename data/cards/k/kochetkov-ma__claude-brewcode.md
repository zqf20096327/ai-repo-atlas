# kochetkov-ma/claude-brewcode

⭐ 43 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kochetkov-ma/claude-brewcode) · [官网](https://doc-claude.brewcode.app/) · 个人维护

**Claude Code 的插件市场：代码审查、规划、文档与部署工具套件**

面向 Claude Code 用户的插件与 mod 市场仓库，含三部分：mods（通过 `++r` 等占位符注入审查指令、调整规划强度、定时提醒）、plugins（brewcode 准备仓库：语义代码搜索 semble、编码规范、项目 agent、/superreview 审查命令、任务板；brewtools 文本优化、密钥扫描、部署、SSH、subagent 时限；brewdoc 文档同步与发布到 brewpage.app）。共 15 个技能、6 个 agent，通过 `claude plugin` 命令安装，要求 Claude Code 2.1.333+，支持 macOS 13+/Linux，不支持原生 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 mods 通过 ++ 占位符改变 Claude Code 行为（审查、规划强度、提醒）
- 15 个技能、6 个 agent：语义搜索 semble、/superreview 审查、任务板、文本优化
- deploy-admin 支持 GitHub releases、CI/CD、Docker 与 SSH Linux 服务器部署
- semble 搜索在本地机器运行，团队可通过 Git 共享

## 适用场景

- 给 Claude Code 项目一键配置审查命令、规范文档与项目 agent
- 合并前对分支做深度审查并复现发现的问题
- 用文件任务板管理大型任务并通过 ++m 分派给多个 agent
- 把文档或报告一键发布为可分享网页

## 场景标签

`代码审查` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L8: Add-ons for Claude Code, all from one marketplace:
> L11: - **Three plugins** prepare a repository for work with Claude: code search by meaning, written conventions, project

## 星数曲线

```mermaid
xychart-beta
    title "kochetkov-ma/claude-brewcode 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-18", "2027-01-02"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-12-03 41 → 2027-01-02 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6dbe25b886ba` · [字段定义](../../DATASET.md)*
