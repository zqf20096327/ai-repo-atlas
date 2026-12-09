# tjdrhs90/flutter-flame-harness

⭐ 61 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/tjdrhs90/flutter-flame-harness) · 个人维护

**让 AI agent 把 Flutter/Flame 游戏从想法推进到上架的流程编排工具**

面向 Claude Code、Google Antigravity、OpenAI Codex 三个环境的技能/插件集，将游戏开发拆为结构化流水线：市场研究、PRD 规划、视觉设计、生成器与评估器的契约协商及多轮构建循环、AdMob 集成、发布构建、商店截图与提交、上线复盘。默认在 QA 通过后暂停等人工试玩批准，可通过 --auto-deploy/--auto-idea 跳过人工环节。通过插件市场或软链技能目录安装，以斜杠命令触发各阶段技能。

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

- generator–evaluator 构建循环：写码前先协商完成标准，评估器逐步门禁交付
- Phase B 自动化 AdMob 集成、Android+iOS 发布构建、商店截图与提交
- 支持 Claude Code 原生插件、Antigravity 工作区技能、Codex SKILL.md 注入三种接入方式
- --resume 支持恢复暂停的运行；凭证通过环境变量注入，密钥文件被 gitignore 排除

## 适用场景

- 把一个游戏点子交给 agent 自动完成研究、规划、构建到上架的流程
- 为已生成的 Flutter/Flame 游戏自动化 AdMob、构建与商店提交流程
- 在 Claude Code / Antigravity / Codex 间复用同一套游戏开发流水线技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: An autonomous game launch harness for **Claude Code, Google Antigravity, and OpenAI Codex** that takes a Flutter/Fl
> L19: |**Claude Code**|Native plugin (`.claude-plugin`)|`/flame-harness "idea"`|

## 星数曲线

```mermaid
xychart-beta
    title "tjdrhs90/flutter-flame-harness 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-10 61 → 2026-12-09 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b74a3a19950d` · [字段定义](../../DATASET.md)*
