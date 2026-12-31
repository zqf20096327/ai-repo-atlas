# crit-labs/crit

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**让编码代理构建和优化适配 GPU 的 LLM 推理引擎**

crit 是一个供编码代理调用的工具包：代理负责构建引擎，crit 提供运行时基础（请求调度、内存、采样、模型文件读取等）、以插件形式组织的推理加速技术条目、在本机针对目标 GPU 调优的 CUDA/Triton 内核模板，以及基于硬件极限测量的评估套件。构建流程按候选迭代，每步经冒烟检查、消融与 Eval 认证并记录存档。一个引擎可挂载多模型路由，通过 crit serve 在同一地址分发。限制：单模型同时加载，切换需 14–15 秒；无预编译内核，全部本地构建。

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

- 将成熟推理引擎的加速策略提炼为可复用、带测试的插件条目
- 内核以模板形式在本机按模型形状调优，不下载预编译产物
- 一个引擎支持多模型路由，按请求中的 model 字段分发
- 评估套件测量 GPU 物理极限并以 FP64 参考校验内核正确性

## 适用场景

- 为特定 GPU 和模型从零构建一个推理引擎
- 在已有引擎上追加新模型而不影响已认证的既有路由
- 合并多个独立构建的引擎并在单一地址统一提供服务
- 让编码代理按瓶颈选择投机解码、量化投影等加速技术

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L14: **Your coding agent builds the engine; `crit` gives it the runtime, the techniques, the kernels and the measurement
> L130: **Core is the plumbing every engine needs,

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-24", "2026-12-31"]
    y-axis "stars" 52 --> 61
    line [53, 54, 55, 57, 56, 57, 58, 59, 60, 60]
```

2026-12-01 53 → 2026-12-31 60（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `34f137568e7f` · [字段定义](../../DATASET.md)*
