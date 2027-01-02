# mavizao/napkin

⭐ 57 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mavizao/napkin) · [官网](https://huggingface.co/maviga/napkin) · 个人维护

**在 AMD Ryzen AI APU 上本地运行大模型的推理引擎**

面向 AMD RDNA 3.5 GPU + XDNA 2 NPU APU 的原生推理引擎：下载模型、载入 GPU 内存并提供 OpenAI 与 Anthropic 兼容 API、网页聊天与实时仪表盘。GPU 内核、权重加载器与调度器为自研实现；NPU 与 GPU 协同执行推理，支持最多 1M 上下文、128 GB 内存上双模型共存、四个并发请求、图像与扫描 PDF 输入、微调/LoRA 模型导入。支持 Windows 11 与原生 Linux，需 Python 3.12、Git 与 ROCm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容 API，兼容 Claude Code 等客户端
- GPU 与 XDNA 2 NPU 同提示协同推理，含 eco 模式功耗控制
- 最长 1M token 上下文，128 GB 内存支持双模型同时服务
- napkin import 支持 safetensors/GGUF/NVFP4/AWQ/MLX 格式导入微调与 LoRA

## 适用场景

- 在 Ryzen AI Max+ 395 笔记本上本地运行 35B 级模型
- 为 Claude Code 或 OpenAI 客户端提供本地模型后端
- 离线处理带图像与扫描 PDF 的多模态请求
- 导入并服务自己的微调或 LoRA 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L20: NAPKIN downloads a model, loads it into GPU memory and serves it on your machine, with an **OpenAI and Anthropic co
> L21: API**, a web chat and a live dashboard. It does not wrap llama.cpp, vLLM or PyTorch: the GPU kernels, the weight lo
> L56: You need an **AMD Ryzen AI APU with RDNA 3.5 GPU + XDNA 2 NPU** — **Ryzen AI Max+ 395 / 390 / 385 (`gfx1151`, 128 G

## 星数曲线

```mermaid
xychart-beta
    title "mavizao/napkin 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 61
    line [16, 18, 46, 50, 57, 57]
```

2026-12-26 16 → 2027-01-02 57（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8021b189ad75` · [字段定义](../../DATASET.md)*
