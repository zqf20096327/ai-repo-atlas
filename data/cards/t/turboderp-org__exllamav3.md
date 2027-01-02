# turboderp-org/exllamav3

⭐ 2,076 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/turboderp-org/exllamav3) · 个人维护

**本地 GPU 运行 LLM 的量化与推理库**

ExLlamaV3 是在消费级 GPU（NVIDIA CUDA、AMD ROCm）上本地运行大语言模型的推理库，核心是 EXL3 量化（基于 QTIP）与 2–8 位缓存量化，支持张量并行与专家并行、CPU offloading 运行大型 MoE 模型、连续/动态批处理、投机解码与多模态。提供 Transformers 插件及经 TabbyAPI 的 OpenAI 兼容 API。安装需 PyTorch（CUDA 12.4+ 或 ROCm 10.0+），PyPI 包需 CUDA/ROCm 工具链编译，推荐使用预编译 wheel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EXL3 量化（基于 QTIP）与 2–8 位缓存量化
- 张量并行与专家并行推理，支持 CPU offloading 运行大型 MoE 模型
- 通过 TabbyAPI 提供 OpenAI 兼容 API，支持 HF 模型下载与 Jinja2 聊天模板
- 广泛的 HF 模型架构支持（百余个模型家族）与 Transformers 插件

## 适用场景

- 在消费级显卡上本地量化并运行大语言模型
- GPU 资源有限时通过 CPU offloading 运行大型 MoE 模型
- 为本地模型搭建 OpenAI 兼容的推理 API 服务
- 对 HF 上的多种开源模型架构做本地推理实验

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: ExLlamaV3 is an inference library for running local LLMs on modern consumer GPUs (NVIDIA with CUDA, AMD with ROCm), 
> L11: - **Integrations** - Broad HF model support, a Transformers plugin, and an OpenAI-compatible API via TabbyAPI.

## 星数曲线

```mermaid
xychart-beta
    title "turboderp-org/exllamav3 星数(近 23 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1932 --> 2089
    line [1945, 1957, 1973, 1981, 1991, 1994, 2002, 2005, 2011, 2016, 2017, 2023, 2030, 2037, 2044, 2048, 2051, 2054, 2058, 2070, 2074, 2076, 2076]
```

2026-12-09 1,945 → 2027-01-02 2,076（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c154b9afe0e4` · [字段定义](../../DATASET.md)*
