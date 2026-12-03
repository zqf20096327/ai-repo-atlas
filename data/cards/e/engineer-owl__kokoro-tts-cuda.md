# engineer-owl/kokoro-tts-cuda

⭐ 256 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/engineer-owl/kokoro-tts-cuda) · 个人维护 · 中文 README

**Windows CUDA 便携版 Kokoro TTS 语音合成套件**

面向 Windows 10/11 x64 用户的 Kokoro TTS 预配置便携发行包，内含 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动时无需配置全局 Python 环境或手动编译 C++ wheel。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，支持低显存 GPU 的量化卸载，模型与 LoRA 文件集中于单个便携目录。安装途径为门户页面给出的安装命令或下载离线 zip 解压运行。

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

- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 预捆绑 CUDA 12.8 与 Triton 运行时，无需编译
- GGUF/FP8 量化支持 8/12/16/24GB NVIDIA RTX GPU 显存卸载
- FlashAttention-2/SageAttention 加速内核

## 适用场景

- 在 Windows 上离线运行 TTS 语音合成
- 通过 OpenAI 兼容 API 接入本地语音服务
- 低显存显卡上运行量化模型

## 场景标签

`语音合成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Kokoro TTS** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L35: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "engineer-owl/kokoro-tts-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 255 --> 268
    line [267, 256]
```

2026-12-02 267 → 2026-12-03 256（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `b4be1b5689cc` · [字段定义](../../DATASET.md)*
