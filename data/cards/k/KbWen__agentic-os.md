# KbWen/agentic-os

⭐ 252 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/KbWen/agentic-os) · [官网](https://www.kbwen.com/tags/agentic-os/) · 个人维护 · 中文 README

**为 AI 编码 agent 提供规则与工作流治理层**

以仓库内文件形式部署的 AI 编码 agent 治理层：通过 AGENTS.md 提供规则、五步工作流（plan/build/review/test/ship）与检查清单，要求每一步以证据为完成依据。功能包括先写 spec 再写码、按任务类型加载的 13 份清单、secret 扫描 git hook、测试运行记录与校验脚本。安装脚本保留用户已有的 AGENTS.md 并备份冲突文件。README 声明在 Claude 模型上测试，并提示启用规则后小任务 token 用量约翻倍。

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

- 五步工作流，每步需证据才算完成（validate.sh 校验工作轨迹）
- secret 扫描 git hook 阻止含密钥的提交，可在 CI 运行
- 13 份按任务类型加载的检查清单（TDD、调试、认证安全等）
- 通过 deploy_brain.sh 脚本部署到任意项目仓库

## 适用场景

- 让 Claude Code/Codex/Cursor 等 agent 遵守项目自身规则
- 为高风险任务走 plan-implement-review-test 全流程并留证据
- 拦截 agent 提交泄漏的密钥到代码库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Agentic OS is a governance-first layer for AI coding agents: rules, workflows and checks that live in your repo. It
> L25: - **Full workflow for important work.** `/bootstrap` takes a task through plan, implement, review and test, as far 

## 星数曲线

```mermaid
xychart-beta
    title "KbWen/agentic-os 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-24"]
    y-axis "stars" 241 --> 253
    line [242, 243, 244, 246, 248, 249, 248, 249, 250, 251, 252, 252]
```

2026-11-25 242 → 2026-12-24 252（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `375d7f3e1d5b` · [字段定义](../../DATASET.md)*
