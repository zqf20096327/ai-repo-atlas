# ovargas/virtual-team

⭐ 14 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ovargas/virtual-team) · 个人维护

**把 Claude Code/Codex/Antigravity 变成虚拟开发团队的插件**

面向开发者的 agent 插件：在 Claude Code、Codex、Antigravity 三种宿主中注入一组 agents、slash 命令与 skills，构成从想法到交付的开发流水线。机制包括交互式访谈生成 stack.md 作为项目事实源、spec→contracts→plan→implement→review→validate→pr 的分步管线与步骤间交互门控、bug 修复管线带全库模式扫描，以及 legacy 代码接入流程（doctor 审计、tech-review 基线）。日常仅需 5 个命令，其余为可选；flow 中断后可自动检测进度续跑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spec→plan→code→review→PR 全流程管线，步骤间交互门控
- 支持 Claude Code、Codex、Antigravity 三种宿主的原生集成
- 交互式访谈生成 stack.md 项目事实源与 docs/ 结构
- legacy 项目接入流程：doctor 技能审计与 tech-review 基线

## 适用场景

- 在 Claude Code 里用自然语言端到端开发一个新功能
- 修复 bug 时强制全库模式扫描避免漏改
- 为年代久远、缺文档的代码库补齐 stack.md 与部署文档
- 多仓库产品用 hub repo 统一管理决策与 API 契约

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A development-agent plugin that turns Claude Code, Codex, or Google Antigravity into a virtual development team. It 
> L9: |Claude Code|Slash commands, skills, agents, and hooks|Native|

## 星数曲线

```mermaid
xychart-beta
    title "ovargas/virtual-team 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `19c0967dfa30` · [字段定义](../../DATASET.md)*
