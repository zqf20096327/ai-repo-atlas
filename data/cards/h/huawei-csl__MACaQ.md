# huawei-csl/MACaQ

⭐ 461 · C++ · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/huawei-csl/MACaQ) · [官网](https://huawei-csl.com/blog/macaq/) · 组织维护 · 中文 README

**面向本地推理的多模态模型量化工具，支持文本/图像/视频/音频**

MACaQ 是华为 CSL 发布的模型无关校准量化工具：将文本、图像、视频、音频模型量化为低精度格式，输出 GGUF（2/3/4 位）或 W4A4 checkpoint，分别配合 llama.cpp、vLLM、Diffusers、PyTorch 运行。附带 MACaQ-R 流程，可在保持标准 llama.cpp 兼容的前提下精炼已有 GGUF 的权重编码。README 声称可在 32.5 GB 设备内存内 64 分钟量化 122B 参数模型；提供各后端独立环境（Python 3.12）的工作流文档与 Hugging Face 预量化权重下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 llama.cpp、vLLM、Diffusers、PyTorch 四种后端，覆盖文本/图像/视频/音频模型量化
- 输出 2/3/4 位 GGUF 及 W4A4 checkpoint，MACaQ-R 精炼后仍兼容标准 llama.cpp
- 提供 Wan2.2 视频生成的 Diff4Diff 支持（融合 W4A4 kernel，可选 SVD 校正）
- 提供 Ascend（CANN/torch_npu）W4A4 kernel 的 PR 通道

## 适用场景

- 将本地大模型量化为 GGUF 后用 llama.cpp 在本地运行
- 为 vLLM 服务压缩文本模型权重（W4A4 或 weight-only）
- 量化 FLUX.2/Wan2.2 等扩散模型用于图像与视频生成
- 对已有 GGUF 做 MACaQ-R 精炼以降低 KL 散度

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: Quantize and run text, image, video and audio models with llama.cpp, vLLM,
> L31: ## Choose your backend
> L34: - **llama.cpp**: text generation, 2/3/4-bit GGUF.

## 星数曲线

```mermaid
xychart-beta
    title "huawei-csl/MACaQ 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 395 --> 468
    line [401, 403, 414, 421, 428, 429, 435, 437, 440, 443, 445, 446, 449, 448, 450, 451, 453, 456, 460, 462, 461, 460, 461, 461]
```

2026-12-02 401 → 2026-12-31 461（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cde5f8d02f03` · [字段定义](../../DATASET.md)*
