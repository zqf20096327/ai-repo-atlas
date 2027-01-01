# ANative-Lab/OPTHarness

⭐ 32 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ANative-Lab/OPTHarness) · 组织维护

**构建、评测与优化任务专用 LLM agent harness 的模块化框架**

面向开发者的框架：将模型执行任务时的规划、工具调用、记忆与验证行为组织为可配置组件，九大组件族可独立组合。Composer 从自然语言任务描述生成 YAML 配置，Builder 校验后由 Exporter 导出为可独立安装的 Python wheel，其他项目通过 Harness.run() 调用。内置 benchmark 适配器用于固定模型与预算下对比 harness，并提供 GEPA、OPRO、EvoPrompt 等递归自优化算法。模型接入走 OpenAI 兼容 Chat Completions 端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述任务自动生成可编辑 YAML 配置
- 九大组件族（执行/规划/上下文/记忆/工具/技能/多智能体/验证/停止）可独立组合
- 配置与运行时可导出为 Python wheel 供其他项目调用
- 支持 GEPA、OPRO、EvoPrompt 等递归自优化算法

## 适用场景

- 为自己的任务快速构建专属 agent harness
- 固定模型与预算，对比不同 harness 组件对分数的影响
- 把调好的 harness 打包成 wheel 分享给其他项目
- 用 benchmark 结果迭代优化提示词与技能指令

## 场景标签

`Agent 框架` `提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L15: **OPTHarness is a modular framework for building, running, and improving task-specific LLM harnesses.**
> L26: - ⚙️ **Model Configuration**. Configure Composer and target models separately through an OpenAI-compatible Chat Com
> L78: In YAML, `model: openai_chat` selects the communication protocol. The `execution` field selects a harness execution

## 星数曲线

```mermaid
xychart-beta
    title "ANative-Lab/OPTHarness 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 15 --> 33
    line [16, 21, 27, 30, 31, 32]
```

2026-12-25 16 → 2027-01-01 32（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f371638dea64` · [字段定义](../../DATASET.md)*
