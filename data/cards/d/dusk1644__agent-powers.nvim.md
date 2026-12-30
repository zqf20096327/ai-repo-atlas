# dusk1644/agent-powers.nvim

⭐ 12 · Lua · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dusk1644/agent-powers.nvim) · 个人维护

**为 Neovim 用户提供 AI CLI Agent 工作流封装（SDD/审计/Wiki）**

基于 agent-buffer.nvim 的 Neovim 插件，将工程方法论封装为短名 CLI Agent 技能（sdd、audit、wiki、engineering-principles），通过 lazy.nvim 安装，提供 :AgentPowersLaunch 等命令预填充技能调用且默认不自动提交，便于人工检查后再执行。审计工作流强制 fresh 会话并隔离状态，wiki 工作流用 Git 历史维护交叉链接知识库。要求 Neovim 0.13+，MIT 许可。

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

- 内置 sdd/audit/wiki 三种 CLI Agent 技能工作流
- Human-in-the-loop：命令预填充调用且默认不自动提交
- 审计强制 fresh 隔离会话，支持多 CLI 异构配对
- 技能可经 Junction/Symlink 链接至 claude/gemini 等目录

## 适用场景

- 在 Neovim 中驱动 CLI Agent 完成功能开发与重构
- 对整个项目做隔离的盲审计
- 将项目文档维护为 Git 版本化的交叉链接知识库

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L11: **`agent-powers.nvim`** packages battle-tested engineering methodology as short-name CLI Agent **Skills** (`sdd`, `
> L13: - **Host launches cleanly; Skills carry the methodology; the CLI Agent does the work.**

## 星数曲线

```mermaid
xychart-beta
    title "dusk1644/agent-powers.nvim 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-28 12 → 2026-12-30 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c818c5a86fb3` · [字段定义](../../DATASET.md)*
