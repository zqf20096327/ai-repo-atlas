# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**面向 Claude Code 等 AI 编码代理的插件集：审计、git 与发布检查**

一组运行在 Claude Code 内的插件（README 内文称 18 个，描述称 13 个），通过斜杠命令为开发流程补充能力：代码安全/性能/可访问性/合规审计、git 工作流（初始化、预检、提交推送 PR）、提示词改写、技术债检查、SEO/AEO/GEO 检索审计等。其中 12 个插件同时兼容 Codex 与 Cursor，遵循 Agent Plugins 1.0 格式。插件仅读取代码并输出报告，不直接修改源码；部分插件依赖 Claude Code 专属机制（子代理、CLAUDE.md、状态栏）。安装通过各宿主的插件市场命令或 skills CLI 完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安全审计支持三档深度、多次独立检查、SARIF/JSON/Markdown 报告与跨运行追踪
- git 工作流命令覆盖 .gitignore 生成、typecheck/lint/测试预检与 commit-push-PR
- 审计类命令接受参数以支持无人值守定时运行
- 12 个插件同时兼容 Codex 与 Cursor，遵循 Agent Plugins 1.0 标准

## 适用场景

- 在提交前用一条命令跑安全与类型预检
- 定期无人值守执行代码审计并生成报告
- 把团队知识库以 Claude Code 规则形式放进 git
- 审计开源依赖许可并生成 NOTICE/ATTRIBUTION 文件

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: Plugins for prompt writing, git and project workflows, code audits and release checks. All 18 run in Claude Code, an
> L92: The plugins that run in Codex and Cursor follow the Agent Plugins 1.0 format, with a `plugin.json` at the root of e

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-27 37 → 2026-12-26 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a19c00746a1b` · [字段定义](../../DATASET.md)*
