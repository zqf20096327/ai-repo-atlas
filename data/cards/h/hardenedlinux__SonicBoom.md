# hardenedlinux/SonicBoom

⭐ 42 · C++ · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/hardenedlinux/SonicBoom) · [官网](https://hardenedvault.com/sonicboom/) · 组织维护

**无 Python 的本地 LLM 张量运行时与 OpenAI 兼容推理服务器**

以 C++/CUDA 从零实现、经稳定 C ABI 暴露、以 GNU Guile 为一等语言的张量运行时与编译栈，读取 GGUF 模型执行文本生成、投机解码与图像生成，并通过 GNU Artanis 提供 OpenAI 兼容的 HTTP 服务。面向需要在本地 NVIDIA GPU 上运行和基准测试 LLM 的开发者。支持种子化可复现输出、预热表跨机迁移、路由专家模型权重从主机内存流式加载。构建要求 Linux x86-64、CUDA 与特定工具链，无 pip/docker 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 投机解码开启与否输出位级一致，支持种子化采样与回复指纹复现
- 8 GB 卡上流式运行 35B 参数路由专家模型（专家驻留主机内存 DMA）
- OpenAI 兼容服务器（GNU Artanis），自动共享前缀复用，无 API key 校验
- 从 Guile/C 调用，或经 libsonicboom.so 与 Boom IR 编译器

## 适用场景

- 在本地 NVIDIA GPU 上跑 GGUF 模型做推理和代码编辑
- 需要位级可复现的 LLM 输出与基准对比
- 为使用 OpenAI API 的写作工具提供本地后端

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **A native tensor runtime. No Python. One `.so`.**
> L14: SonicBoom is written from the ground up in C++ and CUDA, exposed through a
> L156: ### Serve an OpenAI-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "hardenedlinux/SonicBoom 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 30 --> 43
    line [31, 34, 33, 34, 35, 37, 36, 37, 40, 41, 42]
```

2026-11-07 31 → 2026-12-07 42（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a02946c0b51d` · [字段定义](../../DATASET.md)*
