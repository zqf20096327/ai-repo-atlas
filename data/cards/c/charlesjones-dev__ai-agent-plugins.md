# charlesjones-dev/ai-agent-plugins

⭐ 37 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/charlesjones-dev/ai-agent-plugins) · [官网](https://charlesjones.dev) · 个人维护

**给 Claude Code/Codex/Cursor 用的 18 个工作流与审计插件集**

一组 AI 编码代理插件，覆盖 git 工作流、代码审计（安全/性能/合规/无障碍/技术债）、发布检查、提示词改写、团队知识库与 CLAUDE.md 规则管理等。每个插件以斜杠命令形式提供，按需单独安装；全部 18 个运行于 Claude Code，其中 11 个兼容 Codex 与 Cursor，兼容插件遵循 Agent Plugins 1.0 标准。安装方式包括 Claude Code/Codex 插件市场、Cursor 团队市场、本地文件夹复制，以及 skills.sh 的 npx CLI。Claude Code 专属插件依赖其子代理、规则文件与状态栏机制。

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

- 18 个插件：全部支持 Claude Code，11 个兼容 Codex 与 Cursor
- 审计类插件涵盖安全、性能（含 CI 耗时测量）、开源许可证合规、WCAG 无障碍与技术债
- 兼容 Agent Plugins 1.0 标准格式，其他支持该标准的代理可加载
- 提供 npx skills CLI 与插件市场两种安装途径

## 适用场景

- 提交前用 /git-preflight 做类型检查、lint、安全扫描与测试
- 对小应用做上线前的法律与合规风险审计
- 把设计参考稿转成可复用的设计语言代码画布
- 在多个编码代理之间统一团队规则与知识库

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: Plugins for prompt writing, git and project workflows, code audits and release checks. All 18 run in Claude Code, an
> L36: The Claude Code-only plugins depend on Claude Code subagents, settings files, rules, the status line, CLAUDE.md or 
> L92: The plugins that run in Codex and Cursor follow the Agent Plugins 1.0 format, with a `plugin.json` at the root of e

## 星数曲线

```mermaid
xychart-beta
    title "charlesjones-dev/ai-agent-plugins 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-24 37 → 2026-12-23 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a6326ad3e068` · [字段定义](../../DATASET.md)*
