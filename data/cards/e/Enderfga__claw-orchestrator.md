# Enderfga/claw-orchestrator

⭐ 675 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Enderfga/claw-orchestrator) · [官网](https://github.com/Enderfga/claw-orchestrator#readme) · 个人维护

**为开发者统一调度多个编码代理 CLI 的运行时**

把 Claude Code、Codex、Antigravity、Grok Build、Cursor、OpenCode 及任意 ACP/A2A 代理作为持久会话统一挂在一个 API 后：跨引擎分发任务、代理中途把工作委托给其他引擎、用量上限时会话移交下一引擎。运行时强制执行代理无法自行编写的验收检查（命令、HTTP 探针、diff 策略等），逐轮记录模型、tokens、成本与 CLI 版本，并支持 maxBudgetUsd 花费上限、断点恢复与无人值守 goal 循环。通过 CLI、MCP server、ACP agent、OpenAI 兼容端点、TypeScript SDK 等方式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多个编码代理引擎挂到一个运行时，可在一个任务中跨引擎协作与会话移交
- 运行时执行的验收检查，运行结果为 verified/refuted/unverified
- 跨引擎逐轮成本与来源账本及 maxBudgetUsd 预算上限
- 工作流检查点，支持 resume、retry、timeout、cancel 与 steer

## 适用场景

- 在一个任务里让不同引擎的编码代理分工协作
- 某引擎达到用量上限时把会话移交给另一引擎继续
- 用代理无法篡改的验收检查判定任务是否完成
- 在编辑器（Zed/JetBrains/Neovim 等）里通过 MCP 或 ACP 调用多个引擎

## 场景标签

`多智能体` `编码 Agent` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A Unified Runtime for Coding Agent CLIs
> L21: as persistent sessions behind one API. Agents on different engines work together inside one task: an agent hands
> L78: - 🔌 **Fits your tools**: a CLI, an MCP server, an ACP agent for editors, an A2A agent, an OpenAI-compatible endpoin

## 星数曲线

```mermaid
xychart-beta
    title "Enderfga/claw-orchestrator 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 613 --> 680
    line [618, 622, 624, 625, 626, 635, 639, 641, 642, 644, 646, 653, 656, 658, 661, 663, 665, 669, 672, 673, 674, 675]
```

2026-11-25 618 → 2026-12-24 675（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c4b04051df47` · [字段定义](../../DATASET.md)*
