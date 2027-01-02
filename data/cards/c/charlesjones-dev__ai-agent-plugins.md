# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**为 Claude Code 等 agent 提供的 18 个开发工作流插件集**

一组以命令形式运行的 agent 插件，覆盖 git 工作流（.gitignore 生成、提交/PR）、代码审计（无障碍、安全、性能、技术债、许可证合规）、SEO/文案审计、团队知识库、提示词改写、Swift 发布检查与无人值守审阅流程。全部 18 个插件在 Claude Code 运行，其中 12 个兼容 Codex 与 Cursor（遵循 Agent Plugins 1.0 格式）；Claude Code 专属插件依赖 subagents、CLAUDE.md、状态栏或 T3 Code 工具。通过 marketplace 机制按需安装单个插件，审计类插件参数化以支持无人值守运行。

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

- 18 个插件以 /命令 形式运行，可按需单独安装
- 12 个插件兼容 Codex 与 Cursor，遵循 Agent Plugins 1.0 格式
- 安全审计支持三档深度、SARIF 报告与并行 subagent 审阅
- ai-improve 生成可由其他模型执行的实现计划，不改源码

## 适用场景

- 在 Claude Code 中一键完成 git 初始化、提交与 PR 创建
- 对代码库做安全/性能/无障碍/合规审计并生成报告
- 用 ai-workflow 让分支自动走完审阅、合并与部署流程
- 为团队维护随文件加载的知识库与 CLAUDE.md 规则

## 场景标签

`编码 Agent` `代码审查` `工作流自动化` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: Plugins for prompt writing, git and project workflows, code audits and release checks. All 18 run in Claude Code, an
> L13: Most skills are commands you run by name, such as `/git-init` in Claude Code and Cursor. Some skills work entirely 
> L36: The Claude Code-only plugins depend on Claude Code subagents, settings files, rules, the status line, CLAUDE.md or 

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-04 37 → 2027-01-02 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c9e09ceab822` · [字段定义](../../DATASET.md)*
