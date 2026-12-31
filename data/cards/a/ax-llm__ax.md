# ax-llm/ax

⭐ 3,017 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ax-llm/ax) · [官网](http://axllm.dev) · 组织维护

**多语言 LLM 应用编程框架：签名式结构化生成与 Agent**

TypeScript 优先的 LLM 编程模型，提供签名字符串 DSL 与 f() 构建器的类型化结构化生成、带检查点与记忆的 Agent、GEPA 等指令优化器、类型化程序图 Flows。同一核心编译生成 Python、Java、C++、Go、Rust 库。通过部署配置切换 provider，覆盖结构化抽取、工具调用（ReAct）、多模态、批量与实时音频路径。面向使用 TypeScript 等语言构建 LLM 应用的开发者。C++ 为源码构建，其余语言经各包管理器分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 签名 DSL 与 Standard Schema v1（Zod/Valibot/ArkType）校验接入同一重试管线
- 同一核心编译为 TypeScript/Python/Java/C++/Go/Rust 多语言库
- Agent 支持上下文预算、检查点回放、技能与委派；AxAgent 三阶段 RLM 循环
- ax-improve 技能配合 Codex/Claude Code 修复 agent 并保存回归测试

## 适用场景

- 用类型化签名做结构化信息抽取而免手写 prompt 工程
- 构建带工具调用与流式音频的 LLM agent
- 在多语言技术栈间复用同一套 LLM 程序模型
- 用 GEPA 基于示例集改进 bot 指令

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **Signatures** for typed structured generation: string DSL, fluent `f()`
> L26: - **Agents** with runtime execution, context budgets, checkpoints, action-log
> L40: - **One semantic core** compiled into TypeScript, Python, Java, C++, Go, and

## 星数曲线

```mermaid
xychart-beta
    title "ax-llm/ax 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2997 --> 3018
    line [2998, 3000, 2999, 3001, 3003, 3006, 3007, 3012, 3011, 3012, 3014, 3013, 3014, 3015, 3016, 3017, 3017]
```

2026-12-02 2,998 → 2026-12-31 3,017（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7af4303c8a59` · [字段定义](../../DATASET.md)*
