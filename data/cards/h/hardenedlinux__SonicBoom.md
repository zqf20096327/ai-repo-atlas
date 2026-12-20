# hardenedlinux/SonicBoom

⭐ 51 · C++ · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/hardenedlinux/SonicBoom) · [官网](https://hardenedvault.com/sonicboom/) · 组织维护

**本地 LLM 推理运行时：无 Python 依赖的 C++/CUDA 编译器栈**

以 C++/CUDA 从零实现的推理编译器，通过稳定 C ABI 暴露，GNU Guile 为一等语言，推理路径不含 Python/pip。支持 GGUF 模型加载、推测解码、KV 缓存与前缀复用、LoRA 微调到量化评估的完整流水线，并提供 OpenAI 兼容的 HTTP 服务器（基于 GNU Artanis）。Linux x86-64 发布预编译包，需 NVIDIA GPU 与 CUDA 13.0 运行时；不支持批处理执行。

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

- C++/CUDA 实现，一个 .so 文件，推理无 Python 解释器与 pip
- 推测解码输出与普通解码逐位一致，支持种子采样复现
- 完整训练流水线：ChatML 数据准备、LoRA 微调、合并、词表剪枝、GGUF 量化
- GNU Artanis 实现的 OpenAI 兼容服务器，自动共享会话前缀

## 适用场景

- 在消费级 NVIDIA 显卡上本地运行 GGUF 格式的 LLM
- 通过 OpenAI 兼容 API 为写作/编码工具提供本地后端
- 从语料出发完成微调、量化到部署对话的完整流程
- 需要确定性可复现输出的推理场景

## 场景标签

`推理引擎` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L6: **An optimized AI compiler. No Python. One `.so`.**
> L17: SonicBoom is written from the ground up in C++ and CUDA, exposed through a
> L21:  SonicBoom: fast, exact and lean. The stack runs from Guile, C or an OpenAI-compatible server through one libsonicb
> L190: The server is a GNU Artanis app; its dependencies are listed in

## 星数曲线

```mermaid
xychart-beta
    title "hardenedlinux/SonicBoom 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 33 --> 53
    line [34, 35, 37, 36, 37, 40, 41, 42, 43, 52, 51, 51]
```

2026-11-21 34 → 2026-12-20 51（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `14e18e665de1` · [字段定义](../../DATASET.md)*
