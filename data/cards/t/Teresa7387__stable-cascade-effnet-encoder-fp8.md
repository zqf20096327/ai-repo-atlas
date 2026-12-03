# Teresa7387/stable-cascade-effnet-encoder-fp8

⭐ 189 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Teresa7387/stable-cascade-effnet-encoder-fp8) · 个人维护 · 中文 README

**Windows 便携版 Stable Cascade effnet encoder 分发包，开箱运行**

一个自称预配置、自包含的 Windows 10/11 (x64) 分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，围绕 Stable Cascade 的 effnet encoder.safetensors 文件组织，提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与 workflow JSON 存放于便携目录。安装方式为下载门户给出的命令或 .zip 解压。注意：README 大量重复关键词堆砌，无代码与模型文件本体说明，可信度存疑。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免编译 Windows x64 环境
- 提供本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 量化运行时，面向 8–24GB NVIDIA RTX 显存档位
- 便携目录统一管理 checkpoint、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上免配置 Python 环境直接运行 Stable Cascade effnet encoder
- 通过本地 API 端点接入自有流程
- 低显存显卡上使用量化运行时

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Stable Cascade: effnet encoder.safetensors** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distrib
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Teresa7387/stable-cascade-effnet-encoder-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 188 --> 204
    line [203, 189]
```

2026-12-02 203 → 2026-12-03 189（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `7c0671a25546` · [字段定义](../../DATASET.md)*
