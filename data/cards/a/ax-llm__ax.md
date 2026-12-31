# ax-llm/ax

⭐ 3,017 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ax-llm/ax) · [官网](http://axllm.dev) · 组织维护

**面向多语言开发者的 LLM 编程框架（DSPy 的 TypeScript 实现）**

Ax 提供一套统一的编程模型，用 Signatures（字符串 DSL、f() 构建器或 Standard Schema v1 验证器）声明类型化结构化生成，并覆盖 Agents（上下文预算、检查点、内存、技能、委派）、GEPA 优化器、few-shot 引导与类型化程序图 Flows。TypeScript 版为源实现，编译生成 Python、Java、C++、Go、Rust 库。通过部署配置名切换 provider，流式输出为默认路径。安装以各语言包管理器发布为主，C++ 端口需 CMake 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Signatures 类型化结构化生成，兼容 Zod/Valibot/ArkType
- Agents 运行时含检查点、动作日志回放、内存与技能
- GEPA 优化器与 few-shot 引导生成可移植优化产物
- 同一语义核心编译为 TypeScript/Python/Java/C++/Go/Rust 库

## 适用场景

- 在 TypeScript 中构建带工具调用的 LLM Agent
- 对 LLM 应用做提示词优化与回归测试
- 跨多种编程语言复用同一套 LLM 程序模型
- 结构化抽取、多模态输入与音频转录/合成任务

## 场景标签

`Agent 框架` `提示工程` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L5: One programming model for building with LLMs across TypeScript, Python, Java,
> L28: - **Agents** with runtime execution, context budgets, checkpoints, action-log
> L50: |TypeScript / JavaScript|`@ax-llm/ax` `import { ai, ax, agent, flow } from "@ax-llm/ax"`|Published on npm|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f60ffd67d2e6` · [字段定义](../../DATASET.md)*
