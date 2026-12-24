# promptdriven/pdd

⭐ 1,713 · Markdown · MIT · 推送 2026-12-24 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**面向开发者：提示文件即源码的提示驱动开发 CLI 与 agent 工作流**

PDD 提供一套提示驱动开发工具链：以提示文件为源码，在编码 agent 中先运行并预览行为，再由 agent 生成代码并对照提示自动校验、可开 PR。pdd-cli 通过 npm/PyPI 安装，提供 setup/doctor/lint/accounts 等命令；配套 PDD Accounts 做多账号席位调度（到期优先、限额切换、团队共享与审计）。离线命令无需账号，Prompt Interpreter 访问与 PDD Cloud 需申请和登录。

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

- 提示先于代码：在 agent 中预览行为再生成并校验代码
- pdd setup 一条命令安装 git、Node.js、GitHub CLI、agent 及 MCP 工具
- PDD Accounts 多席位调度：到期优先、限额自动切换、共享不泄露登录凭据
- 支持 Claude Code、Codex、Antigravity 三类编码 agent

## 适用场景

- 在写代码前先用提示验证应用/CLI/API 的行为
- 团队共享编码 agent 席位并优化配额使用
- 由 agent 按提示生成代码并通过校验后提交 PR

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Run your prompts before code exists.
> L30: - **Runs inside your coding agent:** Keep working in Claude Code, Codex, or Antigravity.
> L42:  Or run in your terminal: <code>npm install -g @promptdriven/pdd &amp;&amp; pdd setup</code> · Python/PyPI: <code>u

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 862 --> 1775
    line [938, 990, 1030, 1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1377, 1416, 1444, 1468, 1480, 1494, 1526, 1540, 1570, 1591, 1608, 1618, 1641, 1674, 1699]
```

2026-11-25 938 → 2026-12-24 1,699（+761）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c3cffe3e33f8` · [字段定义](../../DATASET.md)*
