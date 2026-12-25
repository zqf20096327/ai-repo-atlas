# ModelCloud/GPTQModel

⭐ 1,322 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**LLM 量化压缩工具包，支持多硬件加速与多推理后端**

面向 LLM 的量化（压缩）平台，提供模型压缩、评估与运行能力，覆盖 GPU、加速器与 CPU。机制上支持 GPTQ、AWQ、EXL3、NVFP4 等多种量化方法，提供校准配置、断点续跑、KV 缓存压缩与 GGUF 打包导出；通过 HF Transformers/vLLM/SGLang 等生态加载与推理，适配 CUDA、ROCm、XPU、Tenstorrent、华为昇腾 NPU 及 Apple MLX/Metal。以 PyPI 包分发，含 gptqmodel CLI 与 doctor 环境检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种量化方法：GPTQ、AWQ、EXL3、SINQ、NVFP4、FTQ/FITQ 等
- 支持 CUDA、ROCm、XPU、Tenstorrent、昇腾 NPU 与 Apple MLX/Metal
- package() API 可将量化检查点打包为单文件 GGUF 运行时容器
- gptqmodel CLI 提供 doctor 环境检查与量化漂移测量

## 适用场景

- 将大模型量化到低比特以降低显存占用
- 把量化检查点导出为 GGUF 供 llama.cpp 运行
- 在华为昇腾或 AMD ROCm 环境做模型压缩与推理
- 量化任务中断后从检查点恢复续跑

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L27: - **Model support** adds Qwen4 dense and MoE, including 35B-A3B, and Molmo3. `EngramConfig` quantizes Qwen4 MoE’s t

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1294 --> 1324
    line [1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1317, 1318, 1319, 1321, 1322, 1322]
```

2026-11-26 1,296 → 2026-12-25 1,322（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4d082b8cb3eb` · [字段定义](../../DATASET.md)*
