# e0ipso/strikethroo

⭐ 61 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/e0ipso/strikethroo) · [官网](https://strikethroo.canpicasoft.com) · 个人维护

**为 AI 编码助手提供规格驱动任务分解与计划审批的工作流工具**

Strikethroo 以 npm CLI 形式为支持 Agent Skills 格式的 AI 编码助手提供规格驱动开发工作流：将复杂编程请求分解为原子任务并生成依赖映射蓝图，用户在计划阶段审批（/st-create-plan、/st-execute-blueprint 两个命令），执行后可选自动审查门在干净会话中检查累计 diff 并输出经 schema 校验的发现（仅报告不自动修改）。通过十一处 Markdown 钩子、模板与项目上下文文件适配代码库规范，附带 npx serve 启动的本地计划/任务可视化 Web 界面与 validate 工作区一致性检查命令。要求 Node.js 22+，无需 API key。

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

- 计划先行审批门：在生成代码前审阅计划，每个步骤使用干净上下文运行
- 可选自动审查门：干净会话审查累计 diff，输出 schema 校验的报告（不自动应用）
- 纯 Markdown 自定义：11 个钩子点、计划/任务模板、项目上下文文件
- npx strikethroo serve 提供本地计划/任务/依赖图可视化面板

## 适用场景

- 让 Claude Code 等 Agent Skills 兼容助手按规格驱动流程完成复杂编程任务
- 在代码生成前通过计划审批控制 AI 编码产出
- 在 Web 面板中查看 AI 生成计划的任务与依赖进度
- 用 validate 命令在 CI 中检查工作区一致性

## 场景标签

`工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L1: Strikethroo: complex programming requests become atomic, validated tasks through staged, spec-driven refinement
> L63: ## Quick Start
> L83: Requires Node.js 22+ and an assistant that supports the Agent Skills format.

## 星数曲线

```mermaid
xychart-beta
    title "e0ipso/strikethroo 星数(近 4 点)"
    x-axis ["2026-10-27", "2026-11-10", "2026-11-16", "2026-11-29"]
    y-axis "stars" 57 --> 62
    line [58, 59, 61, 61]
```

2026-10-27 58 → 2026-11-29 61（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `81e408e17da4` · [字段定义](../../DATASET.md)*
