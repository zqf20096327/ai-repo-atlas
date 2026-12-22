# xxDoman/llama-mi50-rocm7.2

⭐ 4 · Shell · 推送 2026-12-08 · [GitHub](https://github.com/xxDoman/llama-mi50-rocm7.2) · 个人维护

**为 MI50/MI60/Radeon VII (gfx906) 预构建的 llama.cpp Docker 镜像**

将 llama.cpp b13075 打包为自包含 Docker 镜像，含 llama-server、llama-cli、llama-bench 与 ROCm 7.2.1 及专为 gfx906 编译的补丁版 rocBLAS——因 AMD 自 ROCm 6.5 起不再为该卡提供 rocBLAS 内核。支持 186 种模型架构、14 种 CPU 后端变体（启动时自动选择）、模型内 MTP 投机解码与 -cmoe 专家驻留内存运行方式。镜像不含模型，需用户自备 GGUF 文件挂载至 /models。仅支持 gfx906 卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专为 gfx906 从源码构建的补丁 rocBLAS 5.2.0（156 内核）
- 14 种 libggml-cpu 变体，启动时按主机自动选择
- Qwen4-35B-A3B 模型内 MTP 投机解码（README 记录 44.8→62.4 tok/s）
- -cmoe 将 MoE 专家置于主机内存，85 GiB 权重可运行在 32 GB 卡上

## 适用场景

- 在 MI50/MI60/Radeon VII 上运行 llama-server 提供 OpenAI 兼容 API
- 在大显存不够的机器上将 DeepSeek 类 MoE 模型的专家层放入内存推理
- 对 gfx906 卡基准测试不同量化模型的吞吐

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Prebuilt, self-contained Docker image of llama.cpp for the
> L10: One image = `llama-server` + `llama-cli` + `llama-bench` on ROCm 7.2.1 with a **rocBLAS built for
> L13: **Cards:** AMD Instinct **MI50 / MI60** and **Radeon VII** (Vega 20, `gfx906`). The HIP backend is

## 星数曲线

```mermaid
xychart-beta
    title "xxDoman/llama-mi50-rocm7.2 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4]
```

2026-12-20 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4789a23a55da` · [字段定义](../../DATASET.md)*
