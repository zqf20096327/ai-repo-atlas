# puranikyashaswin/ferrotensor

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/puranikyashaswin/ferrotensor) · [官网](https://ferrotensor.dev) · 个人维护

**在本地 GPU 上预训练、LoRA 微调并运行语言模型的 Rust CLI**

Ferrotensor 是一个以单一 CLI 分发的 Rust 深度学习框架：内核用 WGSL 编写、经 wgpu 运行在 Vulkan/Metal/DX12 后端上，运行时无 Python 依赖。命令链覆盖 GPU 检查（info --check）、按显存规划训练配置（plan）、LoRA 微调、pretrain、chat、adapter 合并以及导出 GGUF v3 供 llama.cpp 与 Ollama 加载，还提供 OpenAI 兼容的本地推理服务。梯度与 PyTorch autograd 在 CI 中做数值对齐校验；文档如实标注编译版 PyTorch 与 MLX-LM 在部分指标上更快、AMD/Intel 真机尚未测试。需 Rust 1.88+，Apple silicon 可取预编译二进制。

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

- WGSL 内核经 wgpu 运行于 Vulkan、Metal、DX12 后端，运行时无 Python
- plan 子命令按本机 GPU 显存选择 batch size、序列长度与 checkpointing
- 导出 GGUF v3 文件供 llama.cpp 与 Ollama 加载
- CI 中梯度与 PyTorch autograd 对齐至 1e-6 内

## 适用场景

- 在自有消费级 GPU 上对小型 Llama 风格模型做 LoRA 微调
- 把微调后的模型合并导出为 GGUF 并导入 Ollama 运行
- 在 Apple silicon 芯片的 Mac 上进行本地模型训练与推理
- 通过本地 OpenAI 兼容 API 向编辑器或 agent 提供模型服务

## 场景标签

`微调` `模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Ferrotensor is one binary that takes a language model from a GPU check to a
> L15: command path: pretrain from random weights, fine-tune with LoRA on a plan that
> L17: file for llama.cpp and Ollama. The kernels are written in WGSL and run through

## 星数曲线

```mermaid
xychart-beta
    title "puranikyashaswin/ferrotensor 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-27"]
    y-axis "stars" 9 --> 19
    line [10, 11, 12, 13, 17, 18, 18]
```

2026-11-28 10 → 2026-12-27 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6228c1281756` · [字段定义](../../DATASET.md)*
