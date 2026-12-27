# promptdriven/pdd

⭐ 1,717 · Markdown · MIT · 推送 2026-12-27 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**开发者用提示词作源代码、由 agent 生成并验证代码的 CLI 工作流**

Prompt Driven Development 提供一个 CLI（pdd-cli）与方法论：提示词文件作为源代码，用户在 Claude Code、Codex 或 Antigravity 等 coding agent 中编写提示，先生成可点击的实时预览，确认后由 agent 生成代码并自动校验其与提示一致，可开 PR。附带 PDD Accounts 功能管理多个 agent 订阅席位，按配额到期顺序切换席位并支持团队共享。npm 安装需 Node.js 22.16+，云端访问需申请 Prompt Interpreter 权限。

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

- 提示词为源、代码为生成物的工作流，自动校验代码与提示一致
- 编码前通过实时预览验证行为
- PDD Accounts 席位管理：到期优先调度、限额自动切换、团队隔离共享
- setup 一键安装 git、Node.js、GitHub CLI、/pdd 技能与 MCP 工具

## 适用场景

- 在写代码前用提示词预览并验证应用行为
- 团队共享管理 Codex/Claude 订阅席位以利用配额
- 让 agent 从提示词生成代码并开 PR

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L30: - **Runs inside your coding agent:** Keep working in Claude Code, Codex, or Antigravity.
> L42:  Or run in your terminal: <code>npm install -g @promptdriven/pdd &amp;&amp; pdd setup</code> · Python/PyPI: <code>u

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 998 --> 1782
    line [1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1377, 1416, 1444, 1468, 1480, 1494, 1526, 1540, 1570, 1591, 1608, 1618, 1641, 1674, 1699, 1713, 1717, 1717]
```

2026-11-28 1,063 → 2026-12-27 1,717（+654）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f6e6c6846c8d` · [字段定义](../../DATASET.md)*
