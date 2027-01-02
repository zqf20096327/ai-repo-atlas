# OraLLMCompress/ora-vllm

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OraLLMCompress/ora-vllm) · 组织维护

**vLLM 的第三方 GGUF/EXL3 CUDA 内核插件**

由 Ora Computing 开发的 vLLM 插件，通过 vllm.general_plugins 入口点接入未经修改的 vllm 与 humming-kernels，在 VRAM 中以单份量化权重直接运行 exact-wire GGUF（16 种格式）与 EXL3 trellis 权重，支持直接流式读取 .gguf 文件而无需中间 safetensors 落盘。提供 serve、pack、tune 子命令，覆盖 llama、qwen2/qwen3、muse-glimmer、deepseek41 等架构，支持 MoE、MTP 投机解码与主机内存卸载，可按 GPU 进行 autotuning。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接流式读取原始 .gguf 文件，不写中间 safetensors
- 以 vllm.general_plugins 入口点安装，无需 vLLM fork
- 支持 GGUF 16 种 exact-wire 格式与 EXL3 11 种内核速率
- 提供 per-GPU CUDA-graph autotuning 与 MoE 显存预算/主机卸载

## 适用场景

- 在 vLLM 上直接服务 GGUF 与 EXL3 量化模型
- 低显存条件下用主机内存卸载运行 MoE 模型
- 对本地 GPU 做量化内核调优并复用 tuning 文件
- 为带 MTP/drafter 的模型配置投机解码服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: `ora-vllm` is a third-party exact-wire GGUF and EXL3 CUDA kernel plugin for vLLM by Ora Computing, running on top of
> L11: - **Stock vLLM and PyPI `humming-kernels`:** Installs as a standard `vllm.general_plugins` entry point (`ora = "ora

## 星数曲线

```mermaid
xychart-beta
    title "OraLLMCompress/ora-vllm 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2027-01-01 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cdf1b0b88dc4` · [字段定义](../../DATASET.md)*
