# mintuz/skills

⭐ 38 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mintuz/skills) · 个人维护

**面向开发者的 Claude Code/Codex/OMP/Antigravity Agent 技能合集**

个人维护的可复用 skills、agents 与插件包仓库，面向 Web 与 iOS 软件开发及个人效率场景。核心机制是通过 marketplace 注册后由 Codex、Claude Code、OMP、Antigravity 四种 harness 从同一 `src/` 目录加载插件；README 提供每种 harness 的安装命令、会话内安装方式、更新命令与各 harness 的调用语法。包含 `adam-mode`（主入口，按请求匹配 playbook 并委托 `adam-agent`）、`gauntlet-loop`（多轮评审）、`arena`（多候选裁决）、`creative-seed`（视觉变体生成）等技能，并附选择指南与真实会话示例 prompt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一技能目录被 Codex、Claude Code、OMP、Antigravity 四种 harness 加载
- 提供每种 harness 的 marketplace 注册、插件安装与更新命令
- 含 adam-mode、gauntlet-loop、arena、creative-seed 等开发工作流技能
- 附技能选择指南与各 harness 的调用语法表

## 适用场景

- 在 Claude Code/Codex 中复用现成的代码评审与 bug 修复工作流
- 给开放性问题做多候选原型并按 rubric 裁决
- 对 UI 设计做多轮评审直至达到设定标准

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Reusable skills, agents and plugin bundles for software development and personal productivity. They work with Codex,
> L119: This section covers the entry points and the skills that I use every day. The Skills tables list every other skill

## 星数曲线

```mermaid
xychart-beta
    title "mintuz/skills 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-12-16", "2026-12-17"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 38, 39, 39]
```

2026-11-18 35 → 2026-12-17 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a473144cd854` · [字段定义](../../DATASET.md)*
