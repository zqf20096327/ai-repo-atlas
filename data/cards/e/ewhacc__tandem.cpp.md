# ewhacc/tandem.cpp

⭐ 211 · C++ · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ewhacc/tandem.cpp) · 个人维护

**llama.cpp 补丁集：让超出显存/内存的 MoE 模型本地推理**

针对 llama.cpp 的补丁集，通过 VRAM 专家缓存 + CPU 计算部分未命中 + 从 RAM/SSD 读取剩余专家的方式，在模型权重超出 GPU 显存甚至 RAM 时运行 MoE 模型，单用户使用。提供 build.sh 构建脚本与 tandem-run.py 启动器（自动挑选参数并启动 llama-server，暴露 OpenAI 兼容 API）。支持 CUDA 与 ROCm 构建，仅 Linux；README 附带与 Strata、Maya 等引擎的实测对比表与按 RAM 选模型文件的 KL 指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- VRAM 专家缓存 + CPU/RAM/SSD 分层的 MoE 卸载机制
- tandem-run.py 启动器自动生成参数并启动 OpenAI 兼容 API
- 支持 CUDA 与 ROCm（HIP）构建，仅 Linux
- 长提示 layer-major 逐层流式读取，减少 SSD 重复读取

## 适用场景

- 在显存和内存都不够装下整个 MoE 权重时本地跑模型
- 消费级显卡上为大型 GGUF 模型选择合适的量化文件
- 单用户本地推理并接入 OpenAI 兼容接口

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: tandem.cpp is a patch set for llama.cpp that runs MoE models much larger than your
> L87: tuning guide for it, prints each flag with a one-line reason and the exact command, then runs `llama-server` in the
> L161: - Linux only. Tuned and tested on NVIDIA (CUDA). AMD (ROCm) works and gets the shared kernel work, but it has had 

## 星数曲线

```mermaid
xychart-beta
    title "ewhacc/tandem.cpp 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 65 --> 224
    line [78, 83, 95, 102, 107, 112, 115, 127, 141, 152, 157, 161, 171, 174, 175, 176, 184, 187, 189, 190, 191, 193, 194, 196, 211]
```

2026-11-17 78 → 2026-12-16 211（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e00325bd1b8b` · [字段定义](../../DATASET.md)*
