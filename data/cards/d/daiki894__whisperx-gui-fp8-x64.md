# daiki894/whisperx-gui-fp8-x64

⭐ 188 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/daiki894/whisperx-gui-fp8-x64) · 个人维护

**WhisperX 的 Windows x64 便携整合包，本地语音转录**

将 WhisperX 打包为自包含的 Windows 10/11 x64 发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，无需全局 Python 环境或手动编译 C++ wheel 即可启动。提供一键本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，内置便携式模型与 LoRA 目录管理检查点与工作流 JSON。安装通过 Release 页面的设置命令或离线 .zip 解压完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8 与 Triton 的即开即用 Windows x64 环境
- GGUF/FP8 低显存量化，适配 8-24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型/LoRA/工作流目录管理

## 适用场景

- 在 Windows 本地离线运行 WhisperX 语音转录
- 低显存 GPU 环境下用 FP8 量化运行模型
- 通过本地 API 端点接入其他应用

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: **WhisperX GUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "daiki894/whisperx-gui-fp8-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 187 --> 194
    line [193, 188]
```

2026-12-02 193 → 2026-12-03 188（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c88c1ddc21ed` · [字段定义](../../DATASET.md)*
