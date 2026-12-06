# khromov/svelte-bench

⭐ 192 · TypeScript · 推送 2026-12-05 · [GitHub](https://github.com/khromov/svelte-bench) · [官网](https://khromov.github.io/svelte-bench/benchmark-results-merged.html) · 个人维护

**评测 LLM 生成 Svelte 5 组件能力的基准工具**

基于 OpenAI HumanEval 论文方法构建的 LLM 基准，通过向模型发送提示、生成 Svelte 5 组件并用预定义 Vitest 测试套件自动验证，计算 pass@k 指标。支持约 19 家 LLM 服务商与本地 Ollama，提供环境变量、调试模式与可选 Go TUI 三种执行方式，含上下文文件注入、检查点续跑、指数退避重试与 HTML 结果可视化。要求 Node.js 24 与 pnpm。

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

- 基于 HumanEval 方法计算 pass@1/pass@10 指标
- 接入多家服务商 API，Ollama 本地模型无需 API key
- 支持上下文文件注入与检查点续跑、指数退避重试
- 输出 JSON 结果并生成 HTML 交互可视化

## 适用场景

- 评测各 LLM 编写 Svelte 5 runes 组件的通过率
- 本地批量跑分多个 Ollama 模型并对比生成速度
- 添加自定义测试扩展基准覆盖范围

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: An LLM benchmark for Svelte 5 based on the HumanEval methodology from OpenAI's paper "Evaluating Large Language Mode
> L7: SvelteBench evaluates LLM-generated Svelte components by testing them against predefined test suites. It works by se

## 星数曲线

```mermaid
xychart-beta
    title "khromov/svelte-bench 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-20", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-06"]
    y-axis "stars" 188 --> 193
    line [190, 189, 190, 191, 192, 192]
```

2026-11-06 190 → 2026-12-06 192（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0c4bffd0ceb7` · [字段定义](../../DATASET.md)*
