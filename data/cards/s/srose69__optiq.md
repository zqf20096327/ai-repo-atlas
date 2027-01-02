# srose69/optiq

⭐ 10 · C++ · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/srose69/optiq) · 个人维护

**面向量化工作者的 GGUF 模型 GPU 逐行量化搜索工具**

OptiQ 是针对 GGUF 模型的量化器：在 GPU 上逐行搜索 ggml K/legacy/IQ 类型的量化参数（码本条目、符号、子块乘数、fp16 scale），以真实激活上的层输出误差为目标，优先保护误差超过信号尺度的最差 token。输出为标准 GGUF，体积与同配方 stock 量化相同。仓库是裁剪过的 llama.cpp（仅 CPU 与 CUDA 后端）加 tools/optiq，原生构建于 Linux 与 Windows（MSVC+CUDA）。附带 optiq-quality 工具用 150 个内置多语言提示对比量化与 bf16 输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPU 逐行搜索 K/IQ/legacy 类型量化参数，输出标准 GGUF
- 目标函数基于误差分布尾部（large-deviation 判据），优先保护最差 token
- 搜索 Q2_K–Q6_K、IQ2–IQ4、MXFP4、TQ1_0/TQ2_0 等格式
- 附 optiq-quality 工具：25 种语言 150 条提示逐位置对比参考模型

## 适用场景

- 把 GGUF 模型量化为 K/IQ 系列格式时控制异常 token 误差
- 对量化中难以收敛的层单独提高位宽或保留 bf16 并续跑
- 用量化模型与 bf16 参考在真实提示上做逐位置对比

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: OptiQ is a quantizer for GGUF models. It searches the parameters of supported ggml K, legacy and IQ types (codes or 
> L29: The tree is a trimmed llama.cpp (upstream commit `8e821c7`, CPU and CUDA backends only) plus the OptiQ tools in
> L30: `tools/optiq`. It builds and runs natively on Linux and Windows (MSVC + CUDA); see Build and usage. The engine only

## 星数曲线

```mermaid
xychart-beta
    title "srose69/optiq 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 10
    line [5, 9, 9]
```

2026-12-31 5 → 2027-01-02 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `052cfea4d654` · [字段定义](../../DATASET.md)*
