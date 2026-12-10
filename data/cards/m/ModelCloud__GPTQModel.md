# ModelCloud/GPTQModel

⭐ 1,305 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/ModelCloud/GPTQModel) · [官网](https://x.com/Qubitium) · 组织维护

**面向开发者的 LLM 量化压缩工具包，含多硬件加速支持**

GPTQModel 是一个可扩展的 LLM 量化平台，提供模型压缩、量化评估与量化后推理，覆盖多种 GPU、加速器与 CPU。机制上提供 GPTQ、AWQ、EXL3 等多种量化器，支持校准数据集管理（DataShoal）、断点续跑、分层保存、KV-cache 压缩（SealKV），并可通过 package() API 将量化检查点打包为 llama.cpp GGUF 单文件运行容器。以 PyPI 包形式安装，支持 Transformers、vLLM、SGLang 等运行时加载。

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

- 支持 GPTQ、AWQ、EXL3、NVFP4 等多种量化方法
- 量化运行可按子集粒度断点续跑，产出位级一致检查点
- package() API 可将量化检查点打包为 llama.cpp GGUF 单文件
- 校准激活可溢写至磁盘（spill_path）以降低内存占用

## 适用场景

- 压缩大模型以在有限显存/内存的硬件上部署推理
- 对量化模型做困惑度评估与量化偏差测量
- 将量化检查点打包为 GGUF 供 llama.cpp 使用

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3:  An extensible platform for LLM quantization. Compress, evaluate, and run models across supported GPUs, accelerators
> L41: - **Checkpoints:** Quantization runs can resume at subset granularity, and resume validates the packed tensor schem
> L45: - **Breaking: Accelerate removed.** Weights load through GPT-QModel's own `WeightLoader`. `GPTQModel.load` takes `p

## 星数曲线

```mermaid
xychart-beta
    title "ModelCloud/GPTQModel 星数(近 15 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 1288 --> 1306
    line [1290, 1289, 1290, 1291, 1292, 1293, 1295, 1294, 1295, 1296, 1298, 1297, 1299, 1303, 1305]
```

2026-11-11 1,290 → 2026-12-10 1,305（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9f653da78e62` · [字段定义](../../DATASET.md)*
