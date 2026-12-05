# ModelCloud/GPTQModel

⭐ 1,297 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向 LLM 开发者的多后端量化压缩与推理工具包**

LLM 量化平台：提供 GPTQ、AWQ、EXL3、NVFP4 等多种量化方法，覆盖校准数据管理、断点续跑、按层保存检查点、打包为 GGUF 单文件运行时等流程，并通过 Marlin、EXL3 等 kernel 在 CUDA、ROCm、XPU、Metal 及多种 NPU/CPU 上执行量化推理。以 PyPI 包发布，含 gptqmodel 命令行工具（doctor 环境检查），文档站点与量化指南齐备。面向需要压缩和部署大模型的开发者。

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

- 多量化方法：GPTQ/AWQ/EXL3/NVFP4/SINQ/TWLA 等
- package() API 将量化检查点打包为 llama.cpp GGUF 单文件
- 跨硬件后端：CUDA、ROCm、Metal、Tenstorrent、Apple silicon
- 校准激活可溢写到磁盘（spill_path）降低显存/内存占用

## 适用场景

- 把大模型量化到 2-8 bit 以降低显存占用
- 将量化检查点打包成 GGUF 供 llama.cpp 运行
- 在 AMD ROCm 或国产 NPU 环境下做量化推理

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L33: - **New `package()` API:** `gptqmodel.package(PackageConfig)` converts a quantized checkpoint into a single-file ru

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05"]
    y-axis "stars" 1275 --> 1300
    line [1284, 1277, 1288, 1289, 1290, 1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297]
```

2026-11-02 1,284 → 2026-12-05 1,297（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e26f3c090f99` · [字段定义](../../DATASET.md)*
