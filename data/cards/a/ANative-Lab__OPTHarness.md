# ANative-Lab/OPTHarness

⭐ 32 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ANative-Lab/OPTHarness) · 组织维护

**面向开发者的任务专属 LLM agent harness 构建、运行与优化框架**

OPTHarness 将 harness 定义为模型执行任务时的行为组织方式，把执行、规划、上下文、记忆、工具、技能、多智能体、验证与停止九类机制做成可配置组件。用户用自然语言描述任务，Composer 通过多次模型调用生成可编辑的 YAML 配置，Builder 校验后导出为可安装的 Python wheel，其他项目可直接调用 Harness.run()。内置 benchmark 适配器用于固定模型与预算下的 harness 对比，并支持 GEPA、OPRO 等优化算法迭代改进提示与技能指令。通过 OpenAI 兼容端点分别配置 Composer 与目标模型。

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

- 自然语言任务描述自动生成可编辑 YAML harness 配置
- 九大组件家族（执行/规划/上下文/记忆/工具/技能/多智能体/验证/停止）可独立选配
- 配置与运行时可导出为 Python wheel 供其他项目安装调用
- 内置 benchmark 适配器与 RSI 优化算法（GEPA/OPRO/EvoPrompt 等）

## 适用场景

- 为数学问答、代码修复等具体任务构建专属 agent harness
- 固定模型和基准，逐项更换组件来测量各机制对得分的影响
- 将调好的 harness 打包成 wheel 分享给其他项目直接运行
- 用基准结果和执行轨迹迭代优化提示词与技能指令

## 场景标签

`Agent 框架` `多智能体` `提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L12: **OPTHarness is a modular framework for building, running, and improving task-specific LLM harnesses.**
> L19: - 🧩 **Modular Component Library**. Contributions welcome Combine nine families of mechanisms for execution, plannin
> L23: - ⚙️ **Model Configuration**. Configure Composer and target models separately through an OpenAI-compatible Chat Com

## 星数曲线

```mermaid
xychart-beta
    title "ANative-Lab/OPTHarness 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 33
    line [16, 21, 27, 30, 31, 32, 32]
```

2026-12-25 16 → 2027-01-02 32（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `f40649d6d3de` · [字段定义](../../DATASET.md)*
