# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · 组织维护

**面向 AI 应用开发的通用编程语言：类型化模型调用与编译期安全检查**

Corvid 是一门处于 pre-1.0 阶段的通用编程语言，目标是让界面、后端与 AI 层在同一语言中构建：类型与表声明一次即被数据库、后端、前端和 AI 共用，SDK 从类型化契约生成。AI 相关机制包括：prompt 返回声明类型、不匹配时发送错误重试、编译期成本预算、不可逆工具需 approve 步骤、模型调用记录与 corvid replay 复现、Grounded<T> 来源标记，以及语言内建的测试与评估。macOS/Linux 通过 curl 脚本安装，安装器还会为检测到的编辑器加装扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- prompt 返回声明类型，回复不匹配时携带错误自动重试并计入预算
- 编译期成本预算：超出声明预算的代码无法编译
- 模型/工具调用全量记录，corvid replay 离线复现同一结果
- 不可逆工具调用需 approve 步骤，注入文本经污点检查拦截

## 适用场景

- 用一门语言同时开发 Web 界面、后端服务与 AI agent
- 为 AI 功能建立可复现的调试与回放流程
- 在编译期约束 agent 的工具权限与调用成本

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Build the whole application — interface, backend and AI — in one language, where people and AI agents use the same
> L5: Corvid is a general-purpose programming language. A small app takes a few lines, and a team can build a large AI app
> L106: - **Agents** with typed tools, approvals, budgets, step limits, evaluations and replay. Prompts

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-10-28 258 → 2026-11-30 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e91036e56f06` · [字段定义](../../DATASET.md)*
