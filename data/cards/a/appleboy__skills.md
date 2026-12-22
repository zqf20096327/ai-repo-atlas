# appleboy/skills

⭐ 23 · 推送 2026-12-02 · [GitHub](https://github.com/appleboy/skills) · 个人维护

**面向 Claude Code 与 Codex 的 Agent 技能插件集合**

以插件市场形式分发的 Agent 技能集合，包含 commit-message、copilot-review、codex-review、prompt-audit、pr-prepare、plan-feature、classify-change 七个技能，覆盖提交信息生成、代码审查循环、提示词审计、PR 准备与功能规划等开发环节。通过 Claude Code 的 /plugin 命令或 Codex CLI 的 plugin 子命令安装与更新，各工具独立管理插件，更新后需重启或新开会话加载技能指令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个开发流程技能，含提交信息生成与 PR 准备
- 支持 Claude Code 与 Codex 两种插件管理通道
- copilot-review/codex-review 技能可配合 /loop 重复执行
- 提供插件市场的添加、安装、更新与列表命令

## 适用场景

- 在 Claude Code 中按规范生成 commit message
- 对代码变更执行单轮 AI 审查并循环修复
- 编码前生成功能计划文档并衔接 PR 准备

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: Agent Skills Collection.
> L10: Claude Code and Codex manage plugins separately. Install or update the plugins in each tool you use. Each plugin in
> L69: |Skill|Description|

## 星数曲线

```mermaid
xychart-beta
    title "appleboy/skills 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-13", "2026-12-17", "2026-12-22"]
    y-axis "stars" 22 --> 25
    line [23, 24, 23, 23]
```

2026-11-23 23 → 2026-12-22 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `58e3f1be2624` · [字段定义](../../DATASET.md)*
