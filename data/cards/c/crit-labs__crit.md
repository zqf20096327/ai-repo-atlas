# crit-labs/crit

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**供开发者用编码 agent 构建并优化定制 LLM 推理引擎的工具包**

crit 为编码 agent 提供构建推理引擎所需的运行时基础、可复用优化策略、可调优 GPU kernel 与物理基准评测：核心提供请求调度、内存、采样、模型文件读取等引擎基础能力；推理策略以插件形式沉淀为条目，kernel 以模板形式在用户机器上按 GPU 和模型调优；crit-eval 测量硬件极限并对比引擎表现。使用方式是向编码 agent（如 Claude Code、Codex）给出提示词，由 agent 组装候选引擎并逐轮评测选择。README 未提供直接安装命令，入口为文档站与 Hugging Face 页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将成熟推理引擎的加速策略蒸馏为带测试的可复用插件条目
- 自带 GPU kernel 模板，在用户机器上按模型 shape 调优并对照 FP64 参考校验
- 物理极限评测：测量 GPU 带宽与矩阵乘速率给出引擎剩余性能空间
- 每个候选引擎经质量冒烟检查与消融实验，步骤经 CLI 记录并按 hash 冻结源码

## 适用场景

- 为特定 GPU 和目标 LLM 构建一个定制推理引擎
- 在已有自研推理引擎上定位瓶颈并叠加优化策略
- 用统一基准对比多个自研推理引擎的速度与质量

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L14: **Your coding agent builds the engine; `crit` gives it the runtime, the techniques, the kernels and the measurement
> L79: **Inference is the engine itself: a core every engine runs on, and a curated collection of high-performance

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `44c9267058df` · [字段定义](../../DATASET.md)*
