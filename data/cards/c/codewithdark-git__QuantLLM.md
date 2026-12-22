# codewithdark-git/QuantLLM

⭐ 18 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/codewithdark-git/QuantLLM) · [官网](https://pypi.org/project/quantllm/) · 个人维护

**量化加载与部署 LLM 的 Python 库，一行完成量化和推理**

面向开发者、研究人员和团队的 Python 库，通过 4-bit/8-bit 量化技术对大语言模型进行加载、量化、生成、导出、微调、部署与基准测试。核心是 turbo() 单函数入口，自动检测硬件并选择量化位宽与配置；SmartConfig 按 GPU 显存决定 bits、dtype、flash attention 等参数。支持导出为 GGUF、ONNX、MLX、SafeTensors 格式，提供 OpenAI 兼容 API 服务器和 CLI 工具，模型可推送至 HuggingFace Hub 并生成模型卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- turbo() 单函数完成加载、自动量化、生成、导出、推送全流程
- SmartConfig 按模型规模与 GPU 显存自动选择量化位宽与设备配置
- 支持 BnB 4/8-bit 与 HQQ 2-8-bit 量化，无需校准数据
- 导出 GGUF/ONNX/MLX/SafeTensors，内置 OpenAI 兼容推理服务器

## 适用场景

- 在显存受限的 GPU 上量化加载大模型进行推理
- 对量化模型做 LoRA 微调
- 将模型导出为 GGUF 等格式并推送至 HuggingFace Hub
- 基准测试量化模型的 tokens/sec 与显存占用

## 场景标签

`模型量化` `微调` `推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Load, quantise, serve, benchmark, and push any LLM -- in one line.**
> L47: |**Serve**|`quantllm serve ...`|OpenAI-compatible API, auto-detects GGUF backend|

## 星数曲线

```mermaid
xychart-beta
    title "codewithdark-git/QuantLLM 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e9c9d0eb4f69` · [字段定义](../../DATASET.md)*
