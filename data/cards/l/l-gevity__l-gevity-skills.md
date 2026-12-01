# l-gevity/l-gevity-skills

⭐ 93 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/l-gevity/l-gevity-skills) · [官网](https://l-gevity.nl) · 个人维护

**给编码 agent 用的软件工程技能库：自编排多 agent 完成目标**

ALCHEMY 是一套 25 个可组合技能的软件工程方法库，安装到 Claude Code、Codex、Gemini CLI、Grok CLI 的技能树后，由用户给出目标，系统按 SKIP/DIRECT/ADAPTIVE/FULL 分派技能路线，走 M-A-L-C-E-H-Y 七道结构审查关卡，决定单 agent 还是多 agent 协作，输出裁决（Proceed/Redesign/Drop/Defer）并在验证验收标准后准备 pull request。安装器覆盖 Windows/Linux/macOS，通过 lock 文件记录写入文件，支持卸载；agent 团队设置需要 Python 3，无 Python 3 时技能仍可安装。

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

- 25 个可组合技能，覆盖需求、架构、复杂度、测试、CI/CD、可观测性等
- 四档分派（SKIP/DIRECT/ADAPTIVE/FULL）按变更类型选择技能路线
- 七道结构关卡 M→A→L→C→E→H→Y 按序审查
- alchemy-orchestrate 按需扩展为多 agent 团队，写集与交接以证据校验

## 适用场景

- 让编码 agent 完成一次重构并经过结构审查后提交 PR
- 需要多 agent 协作处理独立包的变更并校验交接
- 用七关卡检查架构边界、复杂度与可测试性
- 配置受保护路径与验收命令后执行无人值守运行

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Give your coding agent an objective. ALCHEMY selects the engineering skills,
> L93: The library contains 25 composable skills. Each has a one-page guide with its

## 星数曲线

```mermaid
xychart-beta
    title "l-gevity/l-gevity-skills 星数(近 13 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-01"]
    y-axis "stars" 40 --> 97
    line [44, 49, 71, 72, 44, 80, 81, 88, 89, 90, 92, 93, 93]
```

2026-10-29 44 → 2026-12-01 93（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `c2365a4a5d54` · [字段定义](../../DATASET.md)*
