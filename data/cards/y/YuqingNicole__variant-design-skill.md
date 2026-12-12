# YuqingNicole/variant-design-skill

⭐ 50 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/YuqingNicole/variant-design-skill) · [官网](https://variantdesign.xyz) · 个人维护

**给 Codex/Claude Code 用的设计技能：一份需求生成 A/B/C 三方向**

以 agent skill 形式分发的 UI 设计工具，安装到 Codex、Claude Code、dsh 等代理的技能目录后在用户自己的项目中运行。Generate 模式检测场景、加载设计系统参考并生成三个各自陈述取舍的方向；UX Review 模式基于 Nielsen Norman 启发式做 13 类可用性评审；Analyze 模式读取既有代码提取设计 token、检测不一致并生成迁移计划。输出 React 组件或零依赖 HTML，带快照回滚与集成前基线校验。需要 Git 与 Node.js 22+，代理需具备文件访问与执行能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次设计简报生成三个可比方向，各自说明优化点与牺牲点
- 13 类 UX 评审：启发式评估、认知负载、深色模式扫描、WCAG 2.1 AA 等
- 读取既有 HTML/CSS/JSX/Vue/Svelte 提取 token 并生成迁移计划
- 快照先行、集成基线校验、可回滚的 undo 机制

## 适用场景

- 在既有 React 项目里一次拿到三个可比的界面方向再择一深化
- 对现有站点做风格一致性审计并合并分散的硬编码样式
- 按 Nielsen 启发式对设计做可用性走查

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: > Open-source agent skill for Codex and Claude Code that turns one design brief into three complete, comparable dire
> L33: ### Generate Mode (default)
> L39: 5. **Ships working code** — Context-aware output: auto-detects React projects and generates `.tsx` components; gene

## 星数曲线

```mermaid
xychart-beta
    title "YuqingNicole/variant-design-skill 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-12-03", "2026-12-12"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-11-13 47 → 2026-12-12 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `bd14d824340b` · [字段定义](../../DATASET.md)*
