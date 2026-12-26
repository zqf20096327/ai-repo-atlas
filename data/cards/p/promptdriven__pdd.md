# promptdriven/pdd

⭐ 1,717 · Markdown · MIT · 推送 2026-12-25 · [GitHub](https://github.com/promptdriven/pdd) · [官网](https://promptdriven.ai) · 组织维护

**让开发者用提示词作为源代码、由 agent 生成并验证代码的 CLI 工具**

PDD 提出以提示文件作为源、代码作为生成产物的开发方法，配套 pdd-cli：在 Claude Code、Codex 或 Antigravity 等 coding agent 内运行，先从提示生成可点击的实时预览，确认后再由 agent 生成代码并自动校验代码与提示一致，可开 PR。安装依赖 Node.js 22.16+ 或 Python 工具链；云端功能（Prompt Interpreter、PDD Cloud）需 GitHub 登录并申请访问权限，离线命令如 lint 无需账号。另含 PDD Accounts 的多席位额度调度与团队共享功能。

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

- 在 coding agent 内以自然语言提示驱动开发并生成实时预览
- 自动校验生成的代码与提示文件一致后才交付
- PDD Accounts 按 seats 管理多个 Codex/Claude/Antigravity 账号额度
- pdd setup 自动安装 git、Node.js、GitHub CLI、MCP 工具等依赖

## 适用场景

- 写正式代码前先用提示词验证应用/CLI/API 的行为
- 让 coding agent 依据提示生成代码并开 PR
- 团队共享管理多个 AI agent 账号席位与用量

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Run your prompts before code exists.
> L30: - **Runs inside your coding agent:** Keep working in Claude Code, Codex, or Antigravity.
> L42:  Or run in your terminal: <code>npm install -g @promptdriven/pdd &amp;&amp; pdd setup</code> · Python/PyPI: <code>u

## 星数曲线

```mermaid
xychart-beta
    title "promptdriven/pdd 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 962 --> 1785
    line [1030, 1063, 1094, 1118, 1186, 1219, 1259, 1308, 1322, 1336, 1377, 1416, 1444, 1468, 1480, 1494, 1526, 1540, 1570, 1591, 1608, 1618, 1641, 1674, 1699, 1713, 1717]
```

2026-11-27 1,030 → 2026-12-26 1,717（+687）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2d9b39b77c7a` · [字段定义](../../DATASET.md)*
