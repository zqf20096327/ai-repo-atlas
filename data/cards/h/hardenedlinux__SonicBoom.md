# hardenedlinux/SonicBoom

⭐ 51 · C++ · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/hardenedlinux/SonicBoom) · [官网](https://hardenedvault.com/sonicboom/) · 组织维护

**C++/CUDA 编写的本地 LLM 推理编译器与 OpenAI 兼容服务器**

以 C++ 与 CUDA 从头实现的推理栈，经稳定 C ABI 暴露，以 GNU Guile 为一等语言，推理过程不涉及 Python 解释器或 pip/wheel。加载 GGUF 模型，支持投机解码、LoRA 微调、词表裁剪与量化，通过 GNU Artanis 提供 OpenAI 兼容 API 服务器；支持将专家权重从宿主内存流式加载以在 8 GB 显卡上运行 35B 参数模型。声明投机解码开关输出位级一致，并附基准测试复现脚本。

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

- C++/CUDA 实现并以稳定 C ABI 暴露，Guile 为一等语言，无 Python 依赖
- 加载 GGUF 模型，覆盖 LoRA 微调、合并、词表裁剪、量化到评估的完整流水线
- 内置 OpenAI 兼容 API 服务器（GNU Artanis），共享前缀自动复用
- 专家权重可从宿主内存流式加载，在 8 GB 卡上运行 35B-A3B 模型

## 适用场景

- 在消费级 NVIDIA GPU 上本地运行 GGUF 量化 LLM
- 为使用 OpenAI API 的写作工具提供本地推理后端
- 复现与上报跨引擎基准测试数据

## 场景标签

`推理引擎` `模型量化` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: SonicBoom is written from the ground up in C++ and CUDA, exposed through a
> L21:  SonicBoom: fast, exact and lean. The stack runs from Guile, C or an OpenAI-compatible server through one libsonicb

## 星数曲线

```mermaid
xychart-beta
    title "hardenedlinux/SonicBoom 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-21"]
    y-axis "stars" 33 --> 53
    line [34, 35, 37, 36, 37, 40, 41, 42, 43, 52, 51, 51]
```

2026-11-22 34 → 2026-12-21 51（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2a18334209d2` · [字段定义](../../DATASET.md)*
