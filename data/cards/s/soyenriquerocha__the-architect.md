# soyenriquerocha/the-architect

⭐ 613 · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/the-architect) · [官网](https://tododeia.com) · 个人维护

**Claude Code 插件：访谈式设计软件架构并生成可构建蓝图**

以 Claude Code 插件形式安装的元智能体：通过 3 题快速或 12–16 题完整访谈确定项目形态（14 种 shape），选定技术栈后生成含 20 个固定章节的 markdown 蓝图，供另一个零上下文的 Claude Code 实例按步骤构建。内置两道强制关卡（澄清标记清零、对抗式预演）与三个子智能体（stack-researcher/baseline-writer/validator），每步构建步骤附 EARS 验收标准与可运行 verify 命令。本身不写应用代码，需 Claude 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 种项目形态、绿地与棕地项目均支持，访谈后生成 20 章节蓝图
- 构建步骤四字段：Do/Done when/Verify/Checkpoint，EARS 形式验收标准
- 三子智能体：版本实时查注册表、独立上下文撰写、对抗式审计返回 PASS/FAIL
- 快速模式（3 问，约 15–25 分钟）与完整模式（12–16 问，约 40–60 分钟）两条入口

## 适用场景

- 启动新项目前生成可供自主构建代理执行的结构化蓝图
- 把口头需求变成带验收标准与验证命令的分步构建计划
- 多构建者并行开发时生成任务 DAG 包

## 场景标签

 · 领域:开发者工具/软件工程自动化

## 证据(README 行号)

> L3:  A Claude Code meta-agent that designs complete software blueprints.
> L12:  Claude Code Plugin
> L56: **Prerequisites:** Claude Code and a Claude subscription. Nothing else.

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/the-architect 星数(近 12 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 599 --> 614
    line [600, 601, 603, 604, 605, 606, 608, 609, 610, 611, 613, 613]
```

2026-12-12 600 → 2027-01-01 613（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1d55adb231b9` · [字段定义](../../DATASET.md)*
