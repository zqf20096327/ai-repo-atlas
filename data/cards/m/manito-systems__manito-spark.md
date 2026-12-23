# manito-systems/manito-spark

⭐ 4 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/manito-systems/manito-spark) · 个人维护

**针对单张 RX 9070 XT 与单一 Qwen 模型的本地 LLM 推理引擎**

MANITO 项目的推理引擎模块：只为 AMD Radeon RX 9070 XT（gfx1201）与 Qwen3.8-27B（IQ3_S GGUF 含 MTP 头）这一种组合设计，明确放弃通用性，针对该卡与该模型编写 kernel、内存布局与解码路径，基于 AMD HRX Loom 编译器与 loom-serve 构建。README 主体是与 llama.cpp b12833 的基准对比（token 生成速度、prompt 处理、VRAM/GTT 占用），并声明其他 GPU、驱动与操作系统未经测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅支持单一 GPU+模型组合（RX 9070 XT 16 GB + Qwen3.8-27B IQ3_S GGUF），支持 96K 发布配置与单独 128K 包
- 基于 AMD HRX Loom 编译器与 loom-serve 构建
- README 提供与 llama.cpp b12833 的逐档基准数据（1K–128K context）与 VRAM/GTT 峰值记录
- 为本地编码 agent 提供长上下文服务

## 适用场景

- 在 RX 9070 XT 上以长上下文本地运行 Qwen3.8-27B
- 为本地编码 agent 提供推理后端
- 研究针对单卡单模型的解码路径与显存布局优化

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L38: Spark is that engine: an inference engine built for **one GPU and one model**. The GPU is an AMD Radeon RX 9070 XT 
> L72: - Spark runs one model on one GPU. Other GPUs, drivers and operating systems are **untested**.

## 星数曲线

```mermaid
xychart-beta
    title "manito-systems/manito-spark 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `264c400818d4` · [字段定义](../../DATASET.md)*
