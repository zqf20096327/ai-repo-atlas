# syahiidkamil/AI-Agent-Software-Engineer-Atlas

⭐ 413 · JavaScript · 推送 2026-12-13 · [GitHub](https://github.com/syahiidkamil/AI-Agent-Software-Engineer-Atlas) · [官网](https://www.npmjs.com/package/swe-atlas) · 个人维护

**把 Claude Code 配置成全流程 AI 软件工程师的文件模板**

SWE-ATLAS 以 skills、subagents、slash commands、hooks 与工程约定等纯文件形式脚手架进工作区，为 Claude Code 提供一套 AI 编码 agent 配置，同一套文件可在 OpenAI Codex 与 Google Antigravity 中运行。机制包括后台并行测试、多项目记忆（每项目保存地图/状态/决策日志）、原型先行规划、密钥仅存终端不出现在对话中、三种 CLAUDE.md 风格（Vanilla/Collaborative/Autonomous）与三档工作区模式。前置要求是已安装 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以纯文件脚手架形式提供 skills、subagents、slash commands、hooks
- 每项目持久记忆：地图、状态、决策与教训笔记
- free-will 技能在自主模式下生成备选方案、证据与决策日志
- 同一工作区文件可在 Claude Code、Codex、Antigravity 间切换

## 适用场景

- 非工程师背景的人想从想法走到可部署的产品
- 一个工作区并行管理多个项目的开发会话
- 让 agent 自主决策并在决策日志中留档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: SWE-ATLAS is an open-source **Claude Code template** and **AI coding agent** setup: skills, subagents, slash comman
> L66: ## Claude Code already has the engine. ATLAS helps you decide what to build.

## 星数曲线

```mermaid
xychart-beta
    title "syahiidkamil/AI-Agent-Software-Engineer-Atlas 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-28", "2027-01-02"]
    y-axis "stars" 407 --> 414
    line [408, 409, 410, 411, 412, 413, 413]
```

2026-12-14 408 → 2027-01-02 413（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a1c2f037224a` · [字段定义](../../DATASET.md)*
