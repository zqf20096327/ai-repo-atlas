# aikostevens/f5-tts-kokoro-local-voice-cloning-fp8

⭐ 85 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/aikostevens/f5-tts-kokoro-local-voice-cloning-fp8) · [官网](https://mafarrecords.com/archive.php?bin=f5-tts-kokoro-local-voice-cloning-fp8) · 个人维护

**Windows 本地语音克隆整合包：F5-TTS 与 Kokoro 的便携 GUI**

面向 Windows x64 的预配置整合发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免去全局 Python 环境冲突与手动编译 C++ wheel。提供一键启动的本地 WebUI（127.0.0.1:7860）及 OpenAI 兼容 API 端点，模型检查点、LoRA 与 workflow JSON 存放于单一便携目录。安装方式为门户页 setup 命令或下载 .zip 离线压缩包解压；要求 NVIDIA RTX GPU，最低 4GB 内存（建议 8GB+）。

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

- 捆绑 CUDA 12.8、Triton 与 FlashAttention-2 的免配置运行环境
- GGUF/FP8 低显存量化，覆盖 8/12/16/24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 服务
- 便携式模型与 LoRA 目录管理

## 适用场景

- 在本地 GPU 上运行 F5-TTS/Kokoro 做语音克隆
- 无需配置 Python 环境即可使用的 Windows 整合包
- 通过 OpenAI 兼容 API 接入本地 TTS 服务

## 场景标签

`语音合成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **F5-TTS & Kokoro Local Voice Cloning GUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distributi
> L17: - **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **F5-TTS & Kokoro Local Voice Clonin
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "aikostevens/f5-tts-kokoro-local-voice-cloning-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 77 --> 176
    line [168, 164, 85]
```

2026-12-02 168 → 2026-12-04 85（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `5c31ef47d654` · [字段定义](../../DATASET.md)*
