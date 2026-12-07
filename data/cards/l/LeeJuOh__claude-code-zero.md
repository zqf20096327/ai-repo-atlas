# LeeJuOh/claude-code-zero

⭐ 52 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/LeeJuOh/claude-code-zero) · 个人维护

**为 Claude Code 用户提供插件与技能的市场合集**

作者在使用编码 agent 过程中构建的个人插件与技能合集，以 Claude Code 插件市场形式分发。包含 PR 描述生成与解释、Codex 第二意见代码评审、Git worktree 配置同步、diff 可视化与图表报告、技能描述触发测试、会话上下文交接、NotebookLM 查询连接器等插件。支持通过 plugin marketplace 完整安装（含 hooks/agents/MCP），或用 npx skills 仅安装技能；另设不再活跃维护的弃用插件区。部分插件亦支持 Codex 与 Antigravity。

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

- open-pr/explain-pr 生成 PR 描述并汇总需人工判断的决策
- codex-advisor 调用 Codex 做第二意见评审并用独立校验器核实发现
- worktree-setup 自动复制 gitignored 配置文件并符号链接大目录
- notebooklm-connector 经 Chrome 查询 NotebookLM 并返回带引用的答案

## 适用场景

- 给 agent 生成的大型 PR 写人类可读的描述
- 在 Claude Code 中直接查询 NotebookLM 笔记本
- 为自建 skill 测试触发与输出质量
- 新 worktree 自动带上本地环境配置

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: > Personal plugins and skills I built from what I needed while using coding agents.
> L73: |Plugin marketplace|Skills, hooks, agents, MCP servers, and scripts|Recommended. Choose the marketplace for a full 
> L104: Plugins that also support Codex or Antigravity include those install commands in their own README.

## 星数曲线

```mermaid
xychart-beta
    title "LeeJuOh/claude-code-zero 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 51 --> 54
    line [53, 52, 52]
```

2026-11-07 53 → 2026-12-07 52（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4a3bb033bc08` · [字段定义](../../DATASET.md)*
