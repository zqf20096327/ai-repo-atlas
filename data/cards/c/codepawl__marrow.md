# codepawl/marrow

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/codepawl/marrow) · 个人维护

**Blood 语言编写的 PyTorch 兼容张量与推理运行时框架**

marrow 以 Blood 语言实现 PyTorch 兼容的张量、自动微分、神经网络模块、优化器、分词器和 .pt2 运行时，按功能拆为 marrow_core/autograd/nn/optim/io/tokenizer 等多个包。核心场景是用 marrow_run 在无 Python 环境运行导出的 .pt2 模型并输出基准 JSON；另支持原生 CUDA/Metal 训练与图会话。依赖 Blood v0.0.22+ 与 Clang/LLVM，通过 git clone 加脚本构建 CPU CLI，GPU 包为可选 FFI。README 附带基于 JSON 收据的基准数据并承认部分负载慢于 PyTorch/ORTo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch 兼容的 197 个 Core ATen 算子与反向模式自动微分
- marrow_run 无 Python 运行 .pt2 模型，输出延迟基准 JSON
- 可选 marrow_cuda/marrow_metal FFI 包支持原生 CUDA/Metal 训练
- 读取 safetensors、GGUF 与 HuggingFace tokenizer.json

## 适用场景

- 在不装 Python 的环境里运行导出的 PyTorch 模型做推理
- 用 Blood 语言搭建和训练神经网络
- 对 PyTorch 项目做迁移和对照基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  A PyTorch-compatible tensor, autograd, neural network, optimizer, tokenizer, and <code>.pt2</code> runtime in Blood
> L62: 3. Run the exported model without Python using `marrow_run`. It writes `output.npy` and prints `--bench` JSON (`loa
> L105: - **Export and GPU**: `197/197` `.pt2` ops, `marrow-aot` v2, persistent `CudaGraphSession` and `MetalGraphSession`

## 星数曲线

```mermaid
xychart-beta
    title "codepawl/marrow 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 21
    line [5, 16, 18, 19, 20, 20]
```

2026-12-27 5 → 2027-01-02 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2a29fd09cf7a` · [字段定义](../../DATASET.md)*
