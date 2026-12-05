# Micrurus-Ai/Corvid-lang

⭐ 258 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Micrurus-Ai/Corvid-lang) · 组织维护

**用一门语言构建含 AI 的全栈应用，编译期校验模型调用**

Corvid 是一门通用编程语言，目标是让界面、后端与 AI 层在同一程序内声明：类型、表、动作只定义一次，由编译器派生出表单、HTTP 端点、生成的客户端 SDK 与助手可调用工具。针对 AI 场景的机制包括：prompt 返回声明类型并在不匹配时带错误重试、编译期成本预算、不可逆工具的 approve 步骤、不可信文本的污点检查、Grounded<T> 来源标注、调用记录与 corvid replay 复现、内建测试/评估/mock。数据层支持 SQLite 与 Postgres 的类型化表与迁移。项目处于 pre-1.0 活跃开发阶段，提供 macOS/Linux 安装脚本、VS Code 系编辑器扩展、tour 示例与 quickstart。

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

- prompt 返回声明类型，回复不匹配时发送错误重试并计入预算
- 编译期检查成本预算、approve 步骤与不可信文本流向
- 模型/工具调用记录后可用 corvid replay 无模型复现
- 类型/表/动作一次声明，生成客户端 SDK 与 OpenAPI 模式

## 适用场景

- 构建带 agent 与 typed 工具调用的后端服务
- 需要成本上限与审批门禁的 AI 功能开发
- 用录制回放替代真实模型调用来做测试与调试
- 用 SQLite/Postgres 类型化表管理应用数据

## 场景标签

 · 领域:编程语言/AI 应用开发

## 证据(README 行号)

> L3: **Build the whole application — interface, backend and AI — in one language, where people and AI agents use the same
> L5: Corvid is a general-purpose programming language. A small app takes a few lines, and a team can build a large AI app
> L106: - **Agents** with typed tools, approvals, budgets, step limits, evaluations and replay. Prompts

## 星数曲线

```mermaid
xychart-beta
    title "Micrurus-Ai/Corvid-lang 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-27", "2026-11-29", "2026-12-05"]
    y-axis "stars" 256 --> 259
    line [258, 257, 258, 258]
```

2026-11-02 258 → 2026-12-05 258（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `aaf3cec08d6a` · [字段定义](../../DATASET.md)*
