# dilolabs/nosia-nano

⭐ 11 · Cuda · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/dilolabs/nosia-nano) · 组织维护

**单台 DGX Spark 上运行 NemoChonk Nano 的 Rust/CUDA 推理引擎**

以 Rust/CUDA 编写的推理引擎，在单台 NVIDIA DGX Spark（GB10）上为 Mistral NemoChonk Nano 95B-A7B 模型提供 OpenAI 兼容 API 与 CLI 服务，支持流式函数调用、结构化输出与 CUDA 采样。提供三种上下文档位：270K×8 会话标准构建、512K×4 会话 Docker/源码构建，以及需单独构建的实验性 1M 档位。安装脚本自动检测 GPU 与内存、校验模型文件哈希，运行不依赖 Python、PyTorch 或 vLLM。仅支持 Linux AArch64 + GB10 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容 API 与 CLI，支持流式函数调用与结构化输出
- 三种上下文档位：270K×8、512K×4、实验性 1M×2
- 安装脚本自动检测 GPU/内存并校验模型 sha256
- 无需 Python、PyTorch 或 vLLM

## 适用场景

- 在 DGX Spark 上本地部署 95B-A7B MoE 模型并提供 API 服务
- 需要 512K/1M 超长上下文的单机推理场景
- 局域网内为团队提供私有化 LLM 端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: on one **NVIDIA DGX Spark GB10**. The Rust/CUDA engine serves an
> L5: OpenAI-compatible API and a CLI. It supports streamed function calls,
> L11: Neither runtime requires Python, PyTorch or vLLM.

## 星数曲线

```mermaid
xychart-beta
    title "dilolabs/nosia-nano 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 12
    line [4, 5, 6, 7, 8, 9, 11, 11]
```

2026-12-20 4 → 2026-12-31 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `701007796760` · [字段定义](../../DATASET.md)*
