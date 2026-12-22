# aibox22/readmeX

⭐ 660 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/aibox22/readmeX) · 组织维护 · 中文 README

**给 coding agent 用的 README 编写/评审 Agent Skill**

readmex 是一个以 Agent Skill 形式分发的技能包，需运行在支持 Agent Skills 的宿主（如 Cursor、Claude Code、Codex）中。工作流分三步：为无 README 的项目创建草稿、对照仓库内容做证据化评审并输出评分卡、优化静态 SVG 图表资产；也支持按顺序执行全流程的重写模式。仓库扫描与机械检查依赖 Python 3，图表渲染依赖 Node.js 18+，可选 GIF 产出需额外依赖且须用户明确批准。原 PyPI CLI 为遗留版本，不再更新。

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

- 以 Agent Skill 形式分发，通过 /readmex 提示词触发创建/评审/优化/重写四种工作流
- 评审基于仓库清单与机械检查生成证据化评分卡，改动前等待用户批准
- 视觉优化默认输出静态 SVG，图像生成与 GIF 需显式批准
- npx skills add 一行安装，支持选择宿主与项目作用域

## 适用场景

- 为没有 README 的开源项目快速起草文档
- 对现有 README 做对照仓库的核对评审并按优先级修复
- 为 README 生成架构图和工作流图等静态图表

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L30: readmex is an Agent Skill for writing, reviewing, and improving READMEs. It asks the agent to read your repository 
> L104: readmex runs inside an Agent Skills host rather than as a standalone README generator. The host agent follows the 
> L78: npx skills add aibox22/readmeX --skill readmex

## 星数曲线

```mermaid
xychart-beta
    title "aibox22/readmeX 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-19", "2026-12-22"]
    y-axis "stars" 658 --> 673
    line [672, 666, 664, 665, 662, 660, 659, 660, 660]
```

2026-11-23 672 → 2026-12-22 660（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `39e833ca1748` · [字段定义](../../DATASET.md)*
