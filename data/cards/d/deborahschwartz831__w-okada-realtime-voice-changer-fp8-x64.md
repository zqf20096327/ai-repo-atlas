# deborahschwartz831/w-okada-realtime-voice-changer-fp8-x64

⭐ 183 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/deborahschwartz831/w-okada-realtime-voice-changer-fp8-x64) · 个人维护

**为 Windows 用户提供预配置的实时变声运行包，免环境配置即开即用**

W-Okada Realtime Voice Changer v3.5.4 是一个面向 Windows 10/11 x64 的独立便携发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，无需全局 Python 环境或手动编译 C++ wheel。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型与 LoRA 以便携目录组织。安装方式为门户命令或下载离线 .zip 解压；最低要求 4 GB 内存与 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8、Triton、FlashAttention-2 的免编译便携包
- GGUF/FP8 低显存量化，适配 8–24 GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 检查点、LoRA 与工作流 JSON 集中在单一便携目录

## 适用场景

- 在 Windows 上直接运行实时变声而无需配置环境
- 低显存 GPU 上用量化运行时跑语音模型
- 通过本地 API 端点接入其他工具

## 场景标签

 · 领域:音频/语音处理

## 证据(README 行号)

> L13: **W-Okada Realtime Voice Changer** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundle
> L18: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "deborahschwartz831/w-okada-realtime-voice-changer-fp8-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 182 --> 192
    line [191, 183]
```

2026-12-02 191 → 2026-12-03 183（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `17849b24e85d` · [字段定义](../../DATASET.md)*
