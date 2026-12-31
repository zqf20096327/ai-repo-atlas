# doveide/dove

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/doveide/dove) · [官网](https://doveide.com/) · 组织维护

**内置多 agent 团队的原生 GPU 代码编辑器，面向开发者**

dove 是用 Rust 编写、GPU 渲染的原生桌面 IDE，包含 Code、Agents、Changes、Run 四个视图，覆盖编辑、多 agent 编排、diff 审查、构建、测试与调试。内置 agent 系统 Flock 由 lead 规划任务、拆分并行工作给专职 worker，并在任务看板追踪进度；每个编辑以 PR 风格三栏 diff 呈现供逐 hunk 审查。支持接入 Claude、ChatGPT、GitHub Copilot、Gemini 等 95+ provider，或本地服务器；无需账号。支持 Windows/macOS/Linux 预编译包与源码构建；安装器未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Flock 多 agent 系统：lead 规划、专职 worker 并行执行、任务看板追踪
- 可视化 Flows 编辑器以图方式自定义多 agent 团队与触发器
- 三栏 Changes 视图对 AI 编辑做 hunk 级审查与内联评论
- 支持 95+ AI provider（含本地 Ollama/llama.cpp）与按角色分配模型

## 适用场景

- 让 agent 团队并行完成功能开发并逐 hunk 审查改动
- 以图形化流程编排自定义多 agent 工作流
- 在一个窗口内完成构建、测试、调试与 AI 修复

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The native GPU code editor with an agent team built in.
> L28: **dove** is a native desktop IDE written in Rust and rendered on the GPU. Four focused views — **Code**, **Agents**
> L30: Its built-in agent system, **Flock**, plans a task, splits parallel work across specialist workers, runs your build

## 星数曲线

```mermaid
xychart-beta
    title "doveide/dove 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 27
    line [4, 8, 10, 11, 13, 15, 18, 19, 21, 23, 24, 25, 25]
```

2026-12-03 4 → 2026-12-31 25（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5973786a26f3` · [字段定义](../../DATASET.md)*
