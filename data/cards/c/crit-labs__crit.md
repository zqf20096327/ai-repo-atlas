# crit-labs/crit

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**给编码 agent 构建与优化定制 LLM 推理引擎的工具包**

crit 为编码 agent 提供构建和优化推理引擎所需的运行时基础、推理技术与内核资源：Core 提供请求调度、内存、采样、模型文件读取等原生 SDK 基础组件；Techniques 将既有推理引擎的加速策略整理为带测试与消融开关的插件；kernels 以模板形式在本机针对用户 GPU 与模型调优；crit-eval 基于硬件物理上限做速度与质量评估。工作流中每个候选引擎按哈希记录、逐步测量。面向需要定制推理引擎的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Core 提供请求调度、内存、采样、分词、结构化输出等引擎基础组件的原生 SDK
- 推理加速策略整理为带测试与消融开关的插件，可逐项测量收益
- GPU 内核以模板形式在本机针对模型 shapes 调优并对照 FP64 参考校验
- crit-eval 测量硬件带宽与矩阵乘上限，做基于物理限制的引擎评估

## 适用场景

- 让编码 agent 为指定 GPU 与模型构建一个定制推理引擎
- 优化自己已有的推理引擎性能
- 对多个自研推理引擎做可比的速度与质量测量

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L14: **Your coding agent builds the engine; `crit` gives it the runtime, the techniques, the kernels and the measurement
> L216: `crit-eval` is a speed and quality measurement tool to compare inference engines honestly.

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 43 --> 56
    line [45, 44, 45, 47, 48, 47, 48, 49, 50, 51, 52, 53, 54, 55, 55]
```

2026-11-10 45 → 2026-12-06 55（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e63eb93d453a` · [字段定义](../../DATASET.md)*
