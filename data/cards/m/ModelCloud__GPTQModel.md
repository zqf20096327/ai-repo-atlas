# ModelCloud/GPTQModel

⭐ 1,317 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，支持多硬件加速**

GPTQModel 是一个可扩展的 LLM 量化平台，提供模型压缩、评估与运行能力，覆盖 NVIDIA CUDA、AMD ROCm、Intel XPU、Apple Metal/MLX 等后端与 CPU。支持 GPTQ、AWQ、EXL3 等多种量化方法，含校准数据流式落盘、中断后按层恢复量化、checkpoint 分层保存等机制。以 PyPI 包分发，Transformers 仅为测试依赖而非运行时必需。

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

- 多量化方法：GPTQ、AWQ、QQQ、EXL3、SINQ、NVFP4、GGUF 打包等
- 支持 CUDA/ROCm/Metal/MLX/XPU 与 CPU 上的打包推理
- 量化可按子集粒度恢复，校准激活可 spill 到磁盘以降低内存
- package() API 将量化 checkpoint 转为单文件运行时容器（GGUF）

## 适用场景

- 把开源大模型量化到低位宽以便本地部署
- 在 Apple Silicon 或 AMD GPU 上运行量化模型推理
- 中断的量化任务恢复继续跑，节省重算时间

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L43: - **New `package()` API:** `gptqmodel.package(PackageConfig)` converts a quantized checkpoint into a single-file ru

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1292 --> 1317
    line [1295, 1294, 1295, 1296, 1298, 1297, 1299, 1303, 1305, 1306, 1307, 1308, 1309, 1311, 1313, 1315, 1315]
```

2026-11-20 1,295 → 2026-12-19 1,315（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1618455637ac` · [字段定义](../../DATASET.md)*
