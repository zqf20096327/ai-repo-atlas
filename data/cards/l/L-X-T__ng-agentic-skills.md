# L-X-T/ng-agentic-skills

⭐ 16 · Markdown · MIT · 推送 2026-12-03 · [GitHub](https://github.com/L-X-T/ng-agentic-skills) · [官网](https://agentic-software.io/blog/ae-skills) · 个人维护

**面向 Angular 开发的 AI agent 技能库**

Angular 开发的 agent 技能库，作为 Agentic Engineering 博客系列与 ng-agentic 工作坊的配套仓库。技能位于 .agents/skills/ 目录，每个技能为含 SKILL.md 的文件夹并按需加载支持文件，分为自研（MIT）与改编自公开来源两类，来源记录于 skill-sources.json。覆盖应用生成、signal forms、测试、迁移、代码评审等，并附 AGENTS.md、CODING_STANDARDS.md 与 Angular 编码风格指南；完整安装步骤在外部工作坊 README 中，本仓库未给出独立安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能按文件夹组织，SKILL.md 配 references/scripts/assets 按需加载
- 自研技能 MIT 许可，第三方技能来源记录于 skill-sources.json
- 附 Angular 编码风格指南与人机共用的工作约定文件
- 指令集按模型代际持续重新评估，而非一次性成品

## 适用场景

- 为 Angular 项目配置 AI agent 的技能与指令文件
- 参考其风格指南与 CODING_STANDARDS 建立团队代理开发约定
- 学习技能的组织、维护与淘汰流程

## 场景标签

`代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A library of **agent skills** for Angular work – focused, reusable capabilities an AI agent can invoke
> L21: Skills live under `.agents/skills/`. Each skill is a folder with a `SKILL.md` plus optional
> L32: This sketch outlines the Agentic Engineering workshop arc: one model per role, a harness that loads the repository'

## 星数曲线

```mermaid
xychart-beta
    title "L-X-T/ng-agentic-skills 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8da8cbf6cf4c` · [字段定义](../../DATASET.md)*
