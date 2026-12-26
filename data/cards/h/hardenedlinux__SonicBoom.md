# hardenedlinux/SonicBoom

⭐ 52 · C++ · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/hardenedlinux/SonicBoom) · [官网](https://hardenedvault.com/sonicboom/) · 组织维护

**C++/CUDA 编写的本地 LLM 推理与训练运行时，提供 OpenAI 兼容服务**

以 C++ 与 CUDA 从零编写、通过稳定 C ABI 暴露、以 GNU Guile 为一等语言的 AI 编译器与运行时，编译为单一 .so。支持读取 GGUF 模型进行文本生成、投机解码、图像/视频/TTS 多模态生成，以及 LoRA/全量微调到 GGUF 量化的训练管线；boom serve 提供 OpenAI 兼容 API。面向希望在本地 NVIDIA GPU 上运行与训练模型的开发者。限制：仅支持 Linux x86-64，需自备 CUDA 13.0 运行时、Guile 3.0.9+ 与 guile-json，批量执行尚未覆盖。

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

- 单一 libsonicboom.so 覆盖推理、多模态生成与确定性训练
- 投机解码开启与否输出逐位一致，支持种子采样可复现
- boom serve 提供 OpenAI 兼容 API，自动复用共享前缀
- VRAM 自适应分层驻留，8 GB 卡上流式运行 35B 参数专家模型

## 适用场景

- 在本地 NVIDIA GPU 上运行 GGUF 模型做对话与代码编辑
- 通过 OpenAI 兼容接口把本地模型接入现有客户端
- 在消费级显卡上生成图像与视频并控制显存占用
- 对 ChatML 数据做 LoRA 微调并量化为 GGUF

## 场景标签

`推理引擎` `模型量化` `微调` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L6: **An optimized AI compiler. No Python. One `.so`.**
> L16: SonicBoom is written from the ground up in C++ and CUDA, exposed through a
> L240: ### Serve an OpenAI-compatible API

## 星数曲线

```mermaid
xychart-beta
    title "hardenedlinux/SonicBoom 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 34 --> 53
    line [35, 37, 36, 37, 40, 41, 42, 43, 52, 51, 52, 52]
```

2026-11-27 35 → 2026-12-26 52（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `89ef6e015eac` · [字段定义](../../DATASET.md)*
