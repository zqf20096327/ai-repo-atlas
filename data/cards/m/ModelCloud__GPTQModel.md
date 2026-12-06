# ModelCloud/GPTQModel

⭐ 1,297 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向多硬件的 LLM 量化压缩与推理工具包**

GPTQModel 是一个可扩展的 LLM 量化平台，提供压缩、校准、评估与量化模型运行能力，覆盖 Nvidia CUDA、AMD ROCm、Intel XPU、Tenstorrent、华为昇腾 NPU 及多平台 CPU。内置 GPTQ、AWQ、EXL3、NVFP4、SINQ 等多种量化方法，支持校准中断续跑、逐层保存、KV-cache 量化，并通过 package() API 将量化检查点打包为 llama.cpp 兼容的 GGUF 单文件容器。以 PyPI 包分发，提供 gptqmodel 命令行 doctor 环境检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种量化方法（GPTQ/AWQ/EXL3/NVFP4/SINQ/TWLA 等）与校准数据集管理（DataShoal）
- 量化任务支持子集粒度断点续跑，产出位级一致的检查点
- package() API 将量化检查点打包为 llama.cpp 字节一致的 .gguf 单文件容器
- 支持 CUDA、ROCm、Metal、Tenstorrent、昇腾 NPU 与 CPU 多后端推理

## 适用场景

- 将大模型量化到 2-8 bit 以降低显存占用后本地运行
- 为 llama.cpp/vLLM/SGLang 等运行时准备量化检查点
- 在 AMD ROCm 或国产 NPU 环境做量化推理
- 校准中断后从检查点恢复量化任务

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L34: - **New `package()` API:** `gptqmodel.package(PackageConfig)` converts a quantized checkpoint into a single-file ru

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1275 --> 1300
    line [1277, 1288, 1289, 1290, 1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297, 1297]
```

2026-11-06 1,277 → 2026-12-06 1,297（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `14e64252b8f1` · [字段定义](../../DATASET.md)*
