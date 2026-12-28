# hardenedlinux/SonicBoom

⭐ 60 · C++ · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/hardenedlinux/SonicBoom) · [官网](https://hardenedvault.com/sonicboom/) · 组织维护 · 中文 README

**无 Python 的单文件 AI 编译器推理运行时，覆盖七种模态与训练**

以 C++/CUDA 编写、经 C ABI 暴露并以 GNU Guile 为一等语言的推理与训练运行时，打包为单个 .so 库与 boom CLI。读取 GGUF 模型，覆盖 LLM、图像、视频、TTS、matting、音效与分类七种模态，并支持量化 GGUF 上的 LoRA/QLoRA 训练。通过 boom serve 网关提供 OpenAI 兼容 HTTP 服务与内嵌 Web UI。提供确定性输出（speculation 开关结果逐位一致）与 VRAM 自适应层驻留。提供 Linux x86-64 安装包及 Vulkan 后端构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 .so 覆盖 LLM/图像/视频/TTS/matting/foley/分类七种模态与训练
- OpenAI 兼容 HTTP 服务网关，boom serve 发现模型并提供内嵌 Web UI
- speculation 开关输出逐位一致，提供种子采样与预热表导出
- 量化 7B–9B GGUF 上的 QLoRA 训练与 GGUF 量化导出流水线

## 适用场景

- 在 8 GB 显卡上本地运行大参数量 LLM 与多模态生成
- 为本地模型部署 OpenAI 兼容推理服务
- 在消费级 GPU 上对量化模型做 LoRA/QLoRA 微调
- 在无 CUDA 环境用 Vulkan 运行 LLM 推理

## 场景标签

`语音合成` `多模态` `微调` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L6: **An optimized AI compiler. No Python. One `.so`.**
> L16: SonicBoom is written from the ground up in C++ and CUDA, exposed through a
> L22:  SonicBoom: fast, exact and lean. The stack runs from Guile, C or an OpenAI-compatible server through one libsonicb
> L101: - **One gateway.** `boom serve --models-dir DIR` discovers seven model kinds

## 星数曲线

```mermaid
xychart-beta
    title "hardenedlinux/SonicBoom 星数(近 13 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 33 --> 62
    line [35, 37, 36, 37, 40, 41, 42, 43, 52, 51, 52, 59, 60]
```

2026-11-29 35 → 2026-12-28 60（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `4f49130ffc68` · [字段定义](../../DATASET.md)*
