# Quitetall/tritium

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Quitetall/tritium) · [官网](https://docs.rs/tritium-core) · 个人维护

**三元权重模型推理与训练库，供开发者量化与本地运行 LLM**

Rust 编写的推理与训练基础设施：将稠密神经网络转换为 {-1,0,+1} 三元平面模型，支持 1-3 平面加性 PTQ、校准回执、基于 PyTorch 的 QAT 与精调，并以打包格式在 CPU/CUDA/Metal/ROCm/WASM 等后端执行。附带 tritium CLI 支持 pull/chat/serve，提供 OpenAI 兼容的本地 HTTP API。当前为 1.1.0-rc.2 候选版本，多项发布门槛（wheel/crate/npm 制品、浏览器资格）尚未激活，README 明确区分实现与发布资格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 稠密模型到三元平面的 PTQ 转换，附校准回执与严格字节核算
- 基于 PyTorch STE 的可微 QAT 训练与 Hugging Face 集成
- CPU/CUDA/Metal/ROCm/wgpu/WASM/WebGPU 等多后端打包推理内核
- OpenAI 兼容本地服务（127.0.0.1:8080/v1）与 CLI 聊天

## 适用场景

- 将稠密模型量化为三元权重并在本地 CPU/CUDA 推理
- 对模型做量化感知训练与精调
- 本地起 OpenAI 兼容 API 服务复用已加载模型

## 场景标签

`推理引擎` `模型量化` `微调` · 领域:训练与推理

## 证据(README 行号)

> L15: Tritium is Apache-2.0 infrastructure for converting dense neural networks into
> L79: - Packed inference kernels and runtime adapters for CPU, CUDA, Metal, ROCm,
> L84: - OpenAI-compatible serving with bounded requests, rotating bearer

## 星数曲线

```mermaid
xychart-beta
    title "Quitetall/tritium 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-27 28 → 2026-12-26 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c67401ed6add` · [字段定义](../../DATASET.md)*
