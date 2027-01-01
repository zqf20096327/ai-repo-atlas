# dylantarre/animation-principles

⭐ 837 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/dylantarre/animation-principles) · [官网](https://dylantarre.github.io/animation-principles/examples/pips-leap.html) · 个人维护 · 中文 README

**教 AI 编码代理何时并如何应用迪士尼动画 12 原则的技能集**

将迪士尼动画 12 原则打包为 Agent Skills 格式的技能集合，v2 提供 6 个技能，覆盖设计决策（timing/weight/reduced motion）、Web/移动/视频/游戏四类动效实现，以及用无头浏览器逐帧捕获并测量真实动画效果的 motion-audit。适用于使用 Claude Code、Codex、Cursor 等读取 Agent Skills 格式的 AI 编码代理的前端/动效开发者。通过 npx skills 命令或 Claude Code 插件安装；v1 的 144 个原始技能保留在同路径。motion-audit 需要 Node 22 与 Chrome。作者自述盲测样本小、由 AI 评判。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个技能覆盖 Web、移动、视频、游戏动效与动画审计
- motion-audit 在无头浏览器中逐帧捕获并测量动画帧数据
- 兼容读取开放 Agent Skills 格式的任意代理
- 支持按单个技能或单个代理安装，v1 原始 144 技能保留

## 适用场景

- 让编码代理给界面下拉菜单、弹层等组件加上符合动画原则的动效
- 用 motion-audit 捕获帧来排查页面动画卡顿问题
- 用 Remotion 生成十秒标题动画序列

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Disney's 12 principles of animation, as skills for AI coding agents.** Your agent already knows the principles by 
> L19: Works with any agent that reads the open Agent Skills format, including Claude Code, Codex, Cursor, Antigravity, an

## 星数曲线

```mermaid
xychart-beta
    title "dylantarre/animation-principles 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 615 --> 857
    line [635, 702, 719, 735, 745, 748, 758, 763, 766, 767, 772, 776, 778, 781, 787, 788, 791, 792, 797, 802, 806, 811, 814, 820, 822, 837]
```

2026-11-28 635 → 2027-01-01 837（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1a2f294c6545` · [字段定义](../../DATASET.md)*
