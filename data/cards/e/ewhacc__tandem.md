# ewhacc/tandem

⭐ 10 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ewhacc/tandem) · 个人维护

**在工作站 GPU+CPU 协同上以 vLLM 服务 MoE 大模型的推理引擎**

基于 vLLM 0.31.0 的推理服务引擎，将 DeepSeek-V4.1-Flash 的路由专家以 2-bit VQ 编码存于主机内存，GPU 缓存高频专家，未命中专家由 CPU 与 GPU 并行计算。提供 VQ2、VQ2+FP4、full FP4 三种模式，输出对包内权重为精确结果。保留 stock vLLM 的 OpenAI 兼容服务器、continuous batching、prefix caching 与 DSpark 投机解码。要求 48 GB+ GPU、128–256 GB 内存、AVX-512 CPU、CUDA 13.x，通过 git clone 与安装脚本部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 缓存+CPU 并行计算未命中专家的 tandem 机制，输出精确
- 三种质量模式（VQ2/VQ2+FP4/full FP4）以环境变量切换
- OpenAI 兼容服务器，支持双 GPU 张量并行或辅助 GPU 模式
- 保留 stock vLLM 的 continuous batching、prefix caching 与 DSpark 投机解码

## 适用场景

- 在工作站上以 OpenAI 兼容 API 多流服务 DeepSeek MoE 模型
- 单卡或双卡 GPU 配大内存主机部署 96 GB 级权重
- 按显存/内存预算在速度与精度模式间选择配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Everything else is stock vLLM 0.31.0: the OpenAI-compatible server, continuous batching, prefix caching, and
> L9: Tandem is built on vLLM and on
> L37: Tandem is a serving engine (continuous batching), and the GPU expert cache is what sets its speed. It is

## 星数曲线

```mermaid
xychart-beta
    title "ewhacc/tandem 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 6, 10, 10]
```

2026-12-03 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `096d6185b7f4` · [字段定义](../../DATASET.md)*
