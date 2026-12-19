# ewhacc/tandem.cpp

⭐ 275 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ewhacc/tandem.cpp) · 个人维护

**让 MoE 大模型在显存/内存装不下时本地推理的 llama.cpp fork**

基于 llama.cpp（基线 commit 0a069810e）的 fork，通过把高频专家放入 VRAM 缓存、CPU 分担部分计算、其余从 RAM 或 SSD 读取的方式，运行权重远超 GPU 与内存容量的 MoE 模型。支持 llama.cpp 所支持的任意 MoE 模型，单用户使用；附带 tandem-run.py 启动脚本（Linux+NVIDIA，标准库实现）自动生成运行参数并启动 llama-server，提供 OpenAI 兼容 API。提供 CUDA 与 ROCm/HIP 两套构建路径，README 未提供预编译安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRAM 专家缓存 + CPU 分担 + RAM/SSD 读取的 MoE 卸载机制
- 内存装不下专家时按层逐层处理 prompt（layer-major，自动启用）
- tandem-run.py 一键生成参数并启动 llama-server，OpenAI 兼容 /v1 API
- 支持 CUDA 与 ROCm/HIP 构建，含 KL 散度质量指标与选型表

## 适用场景

- 在消费级显卡（如 16GB 显存）上本地运行数百 GB 权重的 MoE 模型
- 为本地 llama-server 提供 OpenAI 兼容接口做单用户推理
- 按机器的内存/显存条件选择合适的 GGUF 量化文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: tandem.cpp is a fork of llama.cpp that runs MoE models much larger than your
> L109: `tandem-run.py` is one file (Python 3 standard library; Linux + NVIDIA only). It looks at your machine, picks the 
> L111: foreground. When it prints `URL: http://127.0.0.1:8080/` the OpenAI-compatible API is ready at `/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "ewhacc/tandem.cpp 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 85 --> 292
    line [102, 107, 112, 115, 127, 141, 152, 157, 161, 171, 174, 175, 176, 184, 187, 189, 190, 191, 193, 194, 196, 211, 238, 266, 275]
```

2026-11-20 102 → 2026-12-19 275（+173）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7938ad578ad8` · [字段定义](../../DATASET.md)*
