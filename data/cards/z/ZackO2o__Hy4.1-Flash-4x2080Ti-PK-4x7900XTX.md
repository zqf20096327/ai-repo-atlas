# ZackO2o/Hy4.1-Flash-4x2080Ti-PK-4x7900XTX

⭐ 56 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/ZackO2o/Hy4.1-Flash-4x2080Ti-PK-4x7900XTX) · 个人维护 · 中文 README

**在 4×RTX 2080 Ti/7900XTX 上运行 Hy4.1-Flash 的 C++/CUDA 推理引擎**

以 Clean-Room 原生 C++20 + CUDA SM75 PTX（并支持 AMD ROCm RDNA3 HIP）实现的推理引擎，零 Python、零 PyTorch，用于在 4×22GB RTX 2080 Ti（88 GiB VRAM + 192–256GB ECC DDR4）及 4×RX 7900 XTX 上服务 Tencent-Hunyuan Hy4.1-flash-INT4（63.5B MoE，118 GiB DDR4 Engram，1,048,576 token 上下文，原生视觉）。README 提供大量自测基准数据（token 吞吐、RULER 3-needle、多模态与代码代理场景），通过 HTTP 接口提供并发服务；许可为 MITNC-1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 C++20/CUDA SM75 与 AMD ROCm RDNA3 HIP 双路径，零 Python/PyTorch 依赖
- 面向 4×RTX 2080 Ti（88 GiB VRAM）与 4×RX 7900 XTX（96 GiB VRAM）消费级 GPU
- 支持 1,048,576 token 上下文、原生视觉多模态与推测解码（TVD=0 验证）
- 通过 HTTP 提供 C=4/8/16 并发服务并内置 OpenAI 与 Anthropic 工具接口

## 适用场景

- 在旧款 Turing 消费级 GPU 上本地运行 63.5B MoE 模型
- 需要 1M 上下文长文本/长程编码代理的本地推理服务
- 多模态（图像+文本）本地视觉问答与图表 OCR
- 多用户并发的本地 HTTP 推理服务部署

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: ### **Unified Single Engine · 3 Hard Bottom Lines Aligned on Both 4× RTX 2080 Ti & 4× RX 7900 XTX: `1M` Context (`1,
> L11: *100% Clean-Room Native C++20, CUDA SM75 & AMD ROCm RDNA 3 HIP Inference Engine for `Tencent-Hunyuan/Hy4.1-flash-IN
> L24: **HuaTeng `v1.6.0` proves them wrong.** Built from the ground up in **100% original C++20 and hand-tuned CUDA SM75 


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `583781f673d4` · [字段定义](../../DATASET.md)*
