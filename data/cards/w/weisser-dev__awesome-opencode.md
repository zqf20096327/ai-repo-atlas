# weisser-dev/awesome-opencode

⭐ 60 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/weisser-dev/awesome-opencode) · [官网](https://www.npmjs.com/package/@weisser-dev/awesome-opencode) · 个人维护

**为 OpenCode 用户提供 agent/技能/MCP 配置的交互式安装 CLI**

面向 OpenCode（开源 AI 编码 agent）的配置分发工具：收录 108 个按 10 类组织的 agent 定义、15 个技能、3 个技能包与 19 个策展 MCP 服务器。通过 npx 启动交互式 CLI，分析项目后引导完成 agent/技能/模型/MCP 的选择，将 markdown 格式配置生成到 OpenCode 扫描的目录；重跑可识别已有配置，未变更项跳过，编辑过的项需 --force 替换并保留备份。带安装锁文件与 sha256 校验的安全模型，不执行上游脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 108 个 agent 按 10 类组织（核心开发、语言专家、基础设施、质量安全等）
- 交互式 CLI 一条命令完成 agent/技能/模型/MCP 配置生成与启动
- 技能包固定上游 commit 并以 sha256 校验，不执行上游脚本
- 重跑安全：未变更项跳过，编辑项以 --force 替换并保留备份

## 适用场景

- 为 OpenCode 批量配置多个开发领域的 agent
- 按需安装设计/流程/行为类技能包到项目
- 以校验和锁定方式安全引入第三方 agent 技能

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: The most comprehensive collection of agents, skills, and tooling for OpenCode -- the open-source AI coding agent.
> L15: One command. It analyzes your project, walks you through agent/skill/model/MCP setup interactively, generates every
> L237: at the end. Skills go to `.opencode/skills/<name>/SKILL.md` (or `~/.config/opencode/skills/`),

## 星数曲线

```mermaid
xychart-beta
    title "weisser-dev/awesome-opencode 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 47 --> 61
    line [48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 60, 60]
```

2026-11-26 48 → 2026-12-25 60（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `146726477a93` · [字段定义](../../DATASET.md)*
