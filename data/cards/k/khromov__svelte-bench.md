# khromov/svelte-bench

⭐ 194 · TypeScript · 推送 2026-12-17 · [GitHub](https://github.com/khromov/svelte-bench) · [官网](https://khromov.github.io/svelte-bench/benchmark-results-merged.html) · 个人维护

**面向 Svelte 5 组件生成的 LLM 评测基准**

SvelteBench 基于 HumanEval 方法论评测 LLM 生成 Svelte 5 组件的能力：向模型发送提示词生成组件，通过预置的 Vitest 测试套件验证功能正确性，计算 pass@1/pass@10 指标，并以 JSON 与 HTML 可视化报告输出。支持 OpenAI、Anthropic、Ollama 等约 19 家 provider，提供环境变量、批量脚本与可选 TUI 三种执行方式，具备断点续跑、指数退避重试、模型校验，并支持附带上下文文件（如 Svelte 文档）运行。需 Node.js 24 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pass@k 指标评测 LLM 生成 Svelte 5 组件（runes 等现代特性）
- 支持约 19 家 provider，含 Ollama 本地模型免 API key 运行
- 样例级 checkpoint 断点续跑与指数退避重试
- 支持附加上下文文件与内置 HTML 可视化报告

## 适用场景

- 评测不同 LLM 生成 Svelte 5 组件的正确率
- 用本地 Ollama 模型批量跑基准并生成对比报告
- 为 Svelte 组件生成任务添加自定义测试用例

## 场景标签

`模型评测` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: An LLM benchmark for Svelte 5 based on the HumanEval methodology from OpenAI's paper "Evaluating Large Language Mode
> L7: SvelteBench evaluates LLM-generated Svelte components by testing them against predefined test suites. It works by se

## 星数曲线

```mermaid
xychart-beta
    title "khromov/svelte-bench 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 188 --> 195
    line [190, 189, 190, 191, 192, 193, 194, 193, 194, 194]
```

2026-11-19 190 → 2026-12-18 194（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `57e520cbda09` · [字段定义](../../DATASET.md)*
