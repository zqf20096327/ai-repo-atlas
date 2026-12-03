# erikbhat76/qwen-fp8

⭐ 181 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/erikbhat76/qwen-fp8) · 个人维护 · 中文 README

**Windows 便携版 Qwen 本地运行整合包（CUDA/FP8）**

一个预配置的 Windows 10/11 x64 便携发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可直接启动。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与工作流文件集中存放在单一便携目录内。安装方式为通过 Release 门户获取安装命令或下载离线 .zip 解压。注意：该仓库以'Qwen'为题但实为第三方打包分发，与官方通义千问的关系 README 未说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时的便携包
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 针对 8GB–24GB NVIDIA RTX 显卡的低显存量化与内存卸载
- 免全局 Python 环境冲突、免手动 C++ wheel 编译

## 适用场景

- 在 Windows 本地直接运行 Qwen 模型工作室
- 低显存 RTX 显卡上使用 FP8/GGUF 量化推理
- 为本地应用提供 OpenAI 兼容 API 端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **Qwen** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L18: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "erikbhat76/qwen-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 180 --> 189
    line [188, 181]
```

2026-12-02 188 → 2026-12-03 181（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e8742ff5ded9` · [字段定义](../../DATASET.md)*
