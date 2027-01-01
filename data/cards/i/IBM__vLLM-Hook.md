# IBM/vLLM-Hook

⭐ 188 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/IBM/vLLM-Hook) · [官网](https://arxiv.org/abs/2603.06588) · 组织维护

**面向开发者的 vLLM 插件：检查与操控模型内部状态**

IBM Research 开发的 vLLM 插件库（MIA），用于在 vLLM 推理引擎上检查、分析与干预大模型内部操作，包括注意力模式、注意力头、激活值的动态捕获与 activation steering。提供两种运行方式：进程内引擎（MiaLLM）或服务端（vllm serve + MiaClient）。要求 Linux、NVIDIA GPU（CUDA 13）、vLLM V2 model runner，默认运行在 CUDA graphs 下，捕获与 steering 带来几个百分点的解码吞吐开销。支持张量并行，不支持流水线并行。通过 git clone 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型无关的 vLLM 插件系统，不重写模型文件
- 内省（hidden states、Q/K 捕获）与干预（activation steering）能力
- CUDA graphs 默认开启，捕获与 steering 保持引擎 CUDA graphs
- 示例应用：安全护栏、重排序、幻觉检测、增强指令跟随

## 适用场景

- 分析部署在 vLLM 上的模型注意力与激活行为
- 在推理服务中运行安全护栏与幻觉检测
- 通过 activation steering 增强指令跟随

## 场景标签

 · 领域:LLM 推理基础设施/可解释性

## 证据(README 行号)

> L10: MIA is a plugin library designed to let developers and researchers **inspect**, **analyze**, and **steer** the inte
> L18: MIA is vLLM-Hook for vLLM 0.32 and its V2 model runner, under CUDA graphs by default. Two ways to run it:

## 星数曲线

```mermaid
xychart-beta
    title "IBM/vLLM-Hook 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 172 --> 189
    line [173, 175, 176, 179, 180, 182, 185, 187, 188, 188]
```

2026-12-03 173 → 2027-01-01 188（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7e33b418dccf` · [字段定义](../../DATASET.md)*
