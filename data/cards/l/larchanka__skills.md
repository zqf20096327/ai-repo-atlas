# larchanka/skills

⭐ 66 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/larchanka/skills) · [官网](https://larchanka.com) · 个人维护

**面向开发自动化 agent 的 12 个独立技能集合**

为软件开发生命周期各环节提供可独立使用的 agent 技能与配套工具，每个技能为自包含项目并附 SKILL.md 文档。覆盖多 agent 编排（规划/开发/评审/发布）、五维代码评审、遗留代码库上下文生成、Gmail 邮件自动分诊、浏览器自动化测试、任务拆解、重构质量门、Slack 脚本化操作与 TDD 参考等。README 明确列出各技能依赖的运行时与 CLI（Git/gh/Python/Node），并给出 macOS 与 Ubuntu 的依赖安装命令，使用方式为克隆所需技能目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个独立技能，每个为自包含项目并附文档
- agent-loop 编排规划/开发/评审/发布四阶段子 agent，协调器只做编排不读写代码
- 代码评审框架覆盖正确性、可读性、架构、安全、性能五维
- refactoring 技能定义 risk-gate/clone-check/mutant-gate/simplification-gate 四个质量门

## 适用场景

- 让编码 agent 按 TDD 流程实现功能并自动开 PR
- 为遗留代码库批量生成 AI 上下文与结构化文档
- 用多 agent 工作流对 Gmail 邮件做自动分类与草稿回复
- 用脚本安全地读取与发送 Slack 消息

## 场景标签

`多智能体` `浏览器自动化` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: This repository is a collection of independent skills and tools for software development and automation. Each skill
> L14: ### 1. agent-loop

## 星数曲线

```mermaid
xychart-beta
    title "larchanka/skills 星数(近 16 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-25", "2026-11-29", "2026-11-30"]
    y-axis "stars" 4 --> 71
    line [9, 23, 26, 28, 30, 31, 50, 52, 53, 56, 57, 62, 64, 65, 66, 66]
```

2026-10-26 9 → 2026-11-30 66（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `0db4dc521aa5` · [字段定义](../../DATASET.md)*
