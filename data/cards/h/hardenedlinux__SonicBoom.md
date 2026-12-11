# hardenedlinux/SonicBoom

⭐ 52 · C++ · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/hardenedlinux/SonicBoom) · [官网](https://hardenedvault.com/sonicboom/) · 组织维护 · 中文 README

**无 Python 的本地 LLM 推理运行时：给开发者提供可复现推理与 OpenAI 兼容服务**

以 C++/CUDA 从零编写、通过稳定 C ABI 暴露、以 GNU Guile 为一等语言的张量运行时与推理引擎，读取 GGUF 模型文件生成文本，支持投机解码、专家模型权重从主存流式加载、LoRA 微调导出，并经 GNU Artanis 提供 OpenAI 兼容 HTTP 服务。README 给出在 RTX 3050 上与 llama.cpp 的代码编辑与通用推理对比数据，宣称投机解码开关产生逐位一致的输出。构建要求 Linux x86-64、CUDA、CMake 等工具链，从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++/CUDA 实现、稳定 C ABI、Guile 一等语言绑定与 C API（boom_llm_*）
- 支持 GGUF 模型、投机解码（默认开启）与种子采样可复现输出
- 专家模型权重经固定主存 DMA 流式加载，可在 8 GB 显卡上运行 35B 参数路由专家模型
- 内置 GNU Artanis 实现的 OpenAI 兼容 HTTP 服务器，支持流式输出与前缀复用

## 适用场景

- 在本地 NVIDIA 显卡上加载 GGUF 模型做文本生成与代码编辑
- 向 OpenAI 客户端或写作工具提供本地 /v1 接口服务
- 需要投机解码开关输出逐位一致的可复现推理实验
- 在同一张小显存卡上运行路由专家大模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: SonicBoom is written from the ground up in C++ and CUDA, exposed through a
> L18:  SonicBoom: fast, exact and lean. The stack runs from Guile, C or an OpenAI-compatible server through one libsonicb
> L178: The server is a GNU Artanis app; its dependencies are listed in

## 星数曲线

```mermaid
xychart-beta
    title "hardenedlinux/SonicBoom 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 32 --> 53
    line [33, 34, 35, 37, 36, 37, 40, 41, 42, 43, 52, 52]
```

2026-11-12 33 → 2026-12-11 52（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `546e24785a74` · [字段定义](../../DATASET.md)*
