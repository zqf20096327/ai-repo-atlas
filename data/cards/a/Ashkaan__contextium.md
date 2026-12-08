# Ashkaan/contextium

⭐ 38 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/Ashkaan/contextium) · [官网](https://contextium.ai) · 个人维护

**为 AI 编码工具提供持久化上下文的 git 工作台框架**

把所有项目、工作记录与 AI 技能放进一个 git 仓库，由各支持的工具（T3 Code、Claude Code、Codex、Cursor 等）读取同一份 AGENTS.md 与 .agents/ 配置，免去逐工具同步。核心机制包括：思考与实现分离的 Loop 三动词流程、每会话独立 git worktree、spec-kit/MADR 格式的规格与决策记录、提交前自动检查脚本，以及日志/决策记录/git log 三层记忆。技能脚本以 TypeScript 运行于 Node 22.6+，安装器交互式生成配置，MIT 许可。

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

- 一套共享配置（AGENTS.md/.agents/）供多种 AI 编码工具读取
- 每会话独立 git worktree，可并行推进互不冲突的 roadmap 行
- 11 个技能：Loop 流程、两类审计评审、/qa（Playwright 截图检查）等
- 评审跳过撰写该工作的模型，并留下一次性评审记录

## 适用场景

- 让 AI 编码会话跨天保留项目偏好与上下文
- 多个 AI 会话并行开发同一仓库的不同任务
- 以规格与决策记录约束 AI 生成代码的流程与质量

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L3: > Give your AI an operating system.
> L5: Contextium sets up your workbench: one git repo that holds every project you work on, the records of
> L62: The installer's first question is which tool you drive the workbench with. T3 Code is the recommended

## 星数曲线

```mermaid
xychart-beta
    title "Ashkaan/contextium 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-12-06", "2026-12-08"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-08 36 → 2026-12-08 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `511a0f18b4e8` · [字段定义](../../DATASET.md)*
