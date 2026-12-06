# LeeJuOh/claude-code-zero

⭐ 52 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/LeeJuOh/claude-code-zero) · 个人维护

**Claude Code 插件市场：提供 agents/skills/hooks/MCP 等插件**

作者在使用 Claude Code 过程中构建的插件市场仓库，收录多个插件：codex-advisor（二次代码评审）、one-minute-pr（缩短 PR 描述）、worktree-plus（worktree 环境文件管理）、vision-powers（diff 追踪与文档转图表报告）、skill-creator-pro（技能效果对比测试）、toolbox、notebooklm-connector 等，另有 4 个实验性插件。安装走 Claude Code 官方 plugin marketplace 机制或 npx skills CLI（仅装 skills），支持插件启停、更新与卸载管理。MIT 许可，README 有英文与韩文版本。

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

- 提供 Claude Code 插件市场安装（/plugin marketplace add）与 npx skills 两种安装途径
- 插件形式覆盖 skills、hooks、agents、MCP servers、脚本
- 包含 codex-advisor 二次评审、PR 精简、worktree 管理、diff 追踪等开发工作流插件
- 提供插件 enable/disable/update/uninstall 管理命令

## 适用场景

- 给 Claude Code 增加代码二次评审与验证流程
- 让 agent 生成的 PR 描述更精简可审阅
- 在多 worktree 开发中自动复制 .env 与共享缓存
- 在编码会话中查询 NotebookLM 笔记本并带回引用

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: > A plugin marketplace I built from what I needed while using Claude Code.
> L8: Claude Code Plugin Marketplace
> L16: Full install: skills, hooks, agents, MCP servers, scripts — everything the plugin ships.

## 星数曲线

```mermaid
xychart-beta
    title "LeeJuOh/claude-code-zero 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 51 --> 54
    line [53, 52, 52]
```

2026-11-06 53 → 2026-12-06 52（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8578283425f1` · [字段定义](../../DATASET.md)*
