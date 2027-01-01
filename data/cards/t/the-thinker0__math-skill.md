# the-thinker0/math-skill

⭐ 15 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/the-thinker0/math-skill) · 个人维护 · 中文 README

**给 AI 编码代理安装数学研究思维技能的工具**

以 npm 包分发的 Agent Skills 技能包，将名为 math-research-activator 的数学研究技能安装到 Codex、Claude Code、DeepSeek Harness 等客户端。技能内容为六类数学切入点（递推状态、约束代价、对称性等），用于在构思阶段从问题、证明思路或反例出发探索模型设计；随包提供密码学证明审查模块（四张专卡与三本书稿），支持中英文。CLI 提供 install/update/doctor/uninstall 命令，含 3.x 迁移备份与 --dry-run 预览。实验调度由宿主 Agent 执行，本包本身不做计算。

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

- npx 一条命令安装到 Codex/Claude/DeepSeek Harness 三类客户端（--codex/--claude/--dsh）
- 六类数学切入点辅助模型设计构思，中英文与混合语言可用
- 独立的密码学证明审查模块：定义、构造、协议及归约审查
- npm run validate 静态校验 76 条预期，npm test 运行工具回归

## 适用场景

- 给 Claude Code 或 Codex 装一个数学研究辅助技能
- 从数学证明技巧出发讨论模型架构设计
- 审查密码学构造与归约证明

## 场景标签

`科研工具` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: 从问题、证明思路或反例出发，探索 AI 架构中可以改变的表示、交互和决策。中英文均可使用，保留独立的密码学证明审查模块。
> L20: npx -y math-skill@4 install --codex
> L56: |Codex|`--codex`|`~/.agents/skills/math-research-activator/`|`$math-research-activator`|

## 星数曲线

```mermaid
xychart-beta
    title "the-thinker0/math-skill 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-01"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-01 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0efb040e29e8` · [字段定义](../../DATASET.md)*
