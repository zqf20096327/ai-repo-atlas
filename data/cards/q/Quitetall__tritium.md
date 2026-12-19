# Quitetall/tritium

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Quitetall/tritium) · [官网](https://docs.rs/tritium-core) · 个人维护

**三元权重模型的量化、训练与推理库（CUDA/CPU）**

Rust 编写的 Apache-2.0 库：将稠密神经网络转换为 {-1,0,+1} 三元权重模型，支持 1–3 平面的加性 PTQ（含校准回执）与基于 PyTorch STE 的 QAT，并以打包格式在 CPU、CUDA、Metal、ROCm、WASM、WebGPU 等运行时适配器上执行推理，附带 OpenAI 兼容的 HTTP serving。面向研究与工程用户。需注意仓库处于 1.1.0-rc.2 候选阶段，crates.io 仅发布预发布版本，多项发布门禁未通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 加性 PTQ（1–3 三元平面）与 PyTorch QAT 训练，含 Hugging Face 集成
- CPU/CUDA/Metal/ROCm/wgpu/WASM/WebGPU 等多后端推理适配器
- OpenAI 兼容 serving，带 bearer 认证、准入与 OCI/Kubernetes 资产
- 回执式证据体系：校准、谱系、兼容性矩阵与发布门禁工具

## 适用场景

- 把稠密 LLM 量化为 BitNet 式三元模型并测量质量
- 在 CPU 或 CUDA 上以打包三元权重运行推理
- 通过 OpenAI 兼容接口部署三元模型服务

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: Tritium is Apache-2.0 infrastructure for converting dense neural networks into
> L16: compact additive-ternary models, refining or training them with PyTorch, and
> L51: - Packed inference kernels and runtime adapters for CPU, CUDA, Metal, ROCm,

## 星数曲线

```mermaid
xychart-beta
    title "Quitetall/tritium 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-20 28 → 2026-12-19 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `894c3fcd86d7` · [字段定义](../../DATASET.md)*
