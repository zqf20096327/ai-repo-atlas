# YuqingNicole/variant-design-skill

⭐ 51 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/YuqingNicole/variant-design-skill) · [官网](https://variantdesign.xyz) · 个人维护

**面向 Codex/Claude Code 的设计 agent 技能：一份需求生成三个可对比方案**

一个安装在用户项目内运行的 agent 技能，读取设计需求后生成三个共享同一任务与功能、各有取舍的 UI 方向（A/B/C），先快照再编辑并支持回滚。含生成模式（场景检测、设计系统参考加载、质量门检查、React/HTML 输出）、基于 Nielsen 启发式的 UX 审查模式（13 类检查）与既有站点分析模式（token 提取、风格报告、迁移计划）。安装时需完整仓库目录，agent 需具备文件访问与 Node.js 环境。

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

- 一次需求生成三个方向，各自声明优化点与取舍，附推荐理由
- 生成前快照、集成步骤可回滚，不覆盖未确认的用户修改
- UX Review 模式提供 13 类检查（启发式、认知负担、无障碍、暗黑模式等）
- 选中方向可派生完整设计系统并导出 DTCG design tokens

## 适用场景

- 在现有项目中让 agent 产出多个可对比的 UI 方案再挑选
- 对既有页面做可用性与风格一致性审查
- 从选中方案派生设计系统并导出 tokens 到 Figma

## 场景标签

`编码 Agent` `代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: > Open-source agent skill for Codex and Claude Code that turns one design brief into three complete, comparable dire
> L38: 4. **Runs mechanical and visual quality gates** — scans generated code, checks that the three recorded directions a
> L90: To have your agent do it, tell it to read https://variantdesign.xyz/install/agent.md. It asks where to install, che

## 星数曲线

```mermaid
xychart-beta
    title "YuqingNicole/variant-design-skill 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-12-03 50 → 2027-01-01 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bbed23b9ab23` · [字段定义](../../DATASET.md)*
