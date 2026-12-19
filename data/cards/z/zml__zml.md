# zml/zml

⭐ 4,540 · Zig · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/zml/zml) · [官网](https://zml.ai) · 组织维护

**面向多硬件加速器的生产级 AI 推理栈**

ZML 是一个用 Zig、MLIR 和 Bazel 构建的推理栈，目标是把 AI 工作负载与专有硬件解耦：同一份代码可编译到 NVIDIA、AMD、Intel、TPU、Trainium 等加速器，通过平台开关切换目标。内置 LLM 示例 CLI 支持 Llama 3.1/3.2、Qwen 3.5、LFM 2.5，模型可从 Hugging Face、本地目录或 S3 加载。构建依赖 bazel（经 bazelisk 安装），无 pip/docker 安装路径。采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一代码库编译到 NVIDIA/AMD/Intel/TPU/Trainium 多种加速器
- 统一 LLM CLI 示例支持 Llama、Qwen、LFM 模型
- 支持 hf://、本地目录、s3:// 多来源模型加载
- 提供 MNIST、sharding、benchmark 等示例与测试入口

## 适用场景

- 在多种加速器硬件上部署同一套推理代码
- 本地运行 Llama/Qwen 模型的交互式对话
- 学习模型分片与 profiler 输出机制

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: ZML is a production inference stack, purpose-built to decouple AI workloads from proprietary hardware.
> L51: The main LLM example is `//examples/llm`. It currently supports:
> L22: We use `bazel` to build ZML and its dependencies. The only prerequisite is

## 星数曲线

```mermaid
xychart-beta
    title "zml/zml 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4236 --> 4567
    line [4263, 4273, 4295, 4309, 4325, 4342, 4347, 4350, 4351, 4355, 4361, 4370, 4509, 4518, 4522, 4526, 4530, 4533, 4535, 4534, 4537, 4536, 4539, 4540]
```

2026-11-20 4,263 → 2026-12-19 4,540（+277）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ed3303b9dca1` · [字段定义](../../DATASET.md)*
