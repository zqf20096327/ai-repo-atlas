# puranikyashaswin/ferrotensor

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/puranikyashaswin/ferrotensor) · [官网](https://ferrotensor.dev) · 个人维护

**在自有 GPU 上预训练/微调/运行语言模型的 Rust CLI 与张量框架**

单个 Rust 二进制（ferrotensor-cli），提供从 GPU 检查、显存规划、随机权重预训练、LoRA 微调、聊天、适配器合并到导出 GGUF 的完整命令路径；内核用 WGSL 编写，经 wgpu 运行于 Vulkan/Metal/DX12。运行时无 Python，`cargo build` 即工具链。梯度在 CI 中与 PyTorch autograd 校验；README 注明编译版 PyTorch 仍更快、显存更高，AMD 仅过 info --check，Intel 未实测。另提供 pip 安装的 Python 绑定。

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

- plan 命令按 GPU 显存自动选择 batch、序列长度与 checkpointing
- export-gguf 生成 GGUF v3 文件供 llama.cpp/Ollama 加载
- serve 提供 127.0.0.1 的 OpenAI chat completions API（无鉴权）
- 梯度与 PyTorch autograd 在每个 PR 的 CI 中校验（差值 <1e-6）

## 适用场景

- 在消费级 GPU/Apple silicon 上对小型 Llama 风格模型做 LoRA 微调
- 将微调后模型合并并导出 GGUF 供 Ollama 本地运行
- 从随机权重预训练小型模型用于学习实验
- 通过本地 OpenAI 兼容接口把模型接入编辑器或 agent

## 场景标签

`微调` `模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Ferrotensor is one binary that takes a language model from a GPU check to a
> L14: model that runs in Ollama. `cargo install ferrotensor-cli` gives you one
> L20: Python at runtime: `cargo build` is the whole toolchain.
> L68: The `ferrotensor` command (crate `ferrotensor-cli`) takes a small

## 星数曲线

```mermaid
xychart-beta
    title "puranikyashaswin/ferrotensor 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-21"]
    y-axis "stars" 9 --> 19
    line [10, 11, 12, 13, 17, 18, 18]
```

2026-11-27 10 → 2026-12-21 18（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5a4dd3dfe76d` · [字段定义](../../DATASET.md)*
