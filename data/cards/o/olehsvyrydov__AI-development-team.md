# olehsvyrydov/AI-development-team

⭐ 21 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/olehsvyrydov/AI-development-team) · 个人维护

**编辑器内可复用的 AI 开发团队框架：45 个技能与带审批门的流程引擎**

以 Claude Code 插件或通用安装脚本形式分发的 agent 团队框架：包含 15 个核心角色（产品、架构、前后端、QA、安全等）与按需加载的专家技能、workflow-engine（为每张工单分类并记录所需审批门）、版本化的 workflow.yaml（solo/small-team/regulated 预设按变更规模配比流程）。以 Claude Code 插件安装时，在硬性前置门未满足前可机械拦截 git commit/push 与 gh pr create；其余门与编辑器中仅作指令约束。默认零付费账号，文件工单+markdown 知识库，Jira/Confluence 与 MCP memory 为可选覆盖层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 45 个技能：15 角色核心团队+可选专家+自动加载语言技能+流程技能
- workflow-engine 按工单记录审批门，agent 在未满足门前停止
- Claude Code 插件模式下机械拦截 commit/push/PR 创建
- 通用 install.sh 支持 Claude Code/Cursor/Kiro/VS Code 四种编辑器

## 适用场景

- 给多个项目统一安装一套带流程约束的 AI 开发团队
- 在团队中按变更规模（solo/regulated）执行比例化审批流程
- 在 Claude Code 中防止未过架构/安全评审就提交代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: > **A reusable AI agent-team framework for your editor.** 45 agent skills (a 15-agent core team + optional specialis
> L11: The framework is a portable agent layer you install once and use across every project. It ships four things:
> L16: - **Distribution** — a Claude Code **plugin** (declare it once per project; the commit SHA is the version, so every

## 星数曲线

```mermaid
xychart-beta
    title "olehsvyrydov/AI-development-team 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-10", "2026-12-22", "2026-12-28"]
    y-axis "stars" 17 --> 22
    line [18, 20, 21, 21]
```

2026-11-29 18 → 2026-12-28 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `e1c5a8828e03` · [字段定义](../../DATASET.md)*
