# HarcoChen/dsh-vsc-integration

⭐ 23 · TypeScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/HarcoChen/dsh-vsc-integration) · [官网](https://marketplace.visualstudio.com/items?itemName=HarcoChen.dsh-vsc-integration) · 个人维护 · 中文 README

**在 VS Code 中接入 DeepSeek Harness 的 AI 编程扩展**

将 DeepSeek Harness (DSH) 集成到 VS Code 的扩展：在编辑器内提供带编辑器上下文的对话、工具调用审批卡片、并排原生 Diff 审查、持久会话管理（大纲/搜索/归档/导出），并通过 Trace、Activity、token 用量与模型成本估算跟踪任务。可连接已运行的 Runtime（含 attach-only 模式与 Web UI），内置可选的 Laya/Jev 集成提供循环检测、工具修剪与技能路由，API key 加密存于 SecretStorage。需 VS Code 1.106.0+ 与 dsh 0.2.2-rc.1 Runtime。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并排工具 Diff 审查与变更审批，支持 Git 之外的文件
- 编辑器上下文注入：文件、选区、符号、诊断、Git diff、调试暂停状态
- 持久会话独立标签页，支持导出 Markdown/JSON/ZIP
- Trace/Activity/token 用量与成本估算的任务可见性

## 适用场景

- 在 VS Code 里审批 AI 的工具调用并逐个审查文件改动
- 延续跨编辑器与 Web UI 的持久会话
- 按 token 用量与成本估算跟踪 AI 编程任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Bring DeepSeek Harness (DSH) into VS Code. Work with editor context, approve tool calls, review native diffs, and fo
> L24: Requires VS Code **1.106.0+**. The Runtime compatibility target is **dsh 0.2.2-rc.1**.

## 星数曲线

```mermaid
xychart-beta
    title "HarcoChen/dsh-vsc-integration 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-16", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 23, 23]
```

2026-11-27 23 → 2026-12-26 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e390b7987594` · [字段定义](../../DATASET.md)*
