# kiemtn-98/cc-ai-stack

⭐ 4 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kiemtn-98/cc-ai-stack) · 个人维护

**为用 AI 编码代理做软件项目提供技能、工作流与模板的工具箱**

cc-ai-stack 提供一套 skills、工作流、sub-agents 与项目模板，围绕 Claude Code 组织软件项目全流程：discovery → architecture → scaffold → backlog → plan → code → test → review → deploy。CLI 通过 npx 提供项目初始化、已有项目接入、脚手架与文件更新管理；`/cc:*` 命令在 Claude Code 内编排各阶段，并在需求、架构、计划、部署等节点设置人工审批门。README 标注项目状态为 pre-alpha，部分 AWS 部署目标标注为未在真实账户验证。CLI、模板与文档支持英/越双语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CLI 覆盖 init/adopt/detect/scaffold/update/add/remove/doctor 等命令
- 8 个预设技术栈模板（NestJS/FastAPI/Spring Boot/Gin 等）
- 人工审批门与安全 hooks，adopt 不覆盖用户文件且可撤销
- 支持将同一核心工作流规则输出给 Codex、Cursor、Copilot、Gemini CLI、Windsurf

## 适用场景

- 用一条命令初始化带 AI 工作流的新项目
- 在不改动应用代码的前提下给已有仓库接入该工作流
- 在 Claude Code 中按阶段推进需求、架构、开发与部署

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: A toolkit of **skills, workflows, sub-agents and project templates** for running software projects with AI coding ag
> L10: (primarily Claude Code) — from the first idea to production:
> L28: |Claude Code|AI steps (`/cc:*` commands)|

## 星数曲线

```mermaid
xychart-beta
    title "kiemtn-98/cc-ai-stack 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `cea251b20f8e` · [字段定义](../../DATASET.md)*
