# umbercellar/fish-speech-local-ai

⭐ 306 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/umbercellar/fish-speech-local-ai) · 个人维护 · 中文 README

**Fish Speech 语音合成的 Windows 免安装整合包，开箱即用**

将 Fish Speech 语音合成模型打包为 Windows 10/11 x64 的自包含发行版：内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免配置全局 Python 环境和手动编译。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，附模型/LoRA/工作流 JSON 的便携目录。安装方式为发布页下载 zip 解压或页面提供的安装命令，要求 NVIDIA RTX GPU。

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

- 内置 CUDA 12.8/Triton/FlashAttention-2，免手动编译与依赖冲突
- GGUF/FP8 低显存量化，覆盖 8-24GB NVIDIA RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- zip 解压即用的便携发行版

## 适用场景

- 在 Windows 本地离线运行 Fish Speech 语音合成
- 低显存 GPU 上通过量化运行模型
- 通过本地 API 端点接入自己的应用

## 场景标签

`语音合成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Fish Speech** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, T
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "umbercellar/fish-speech-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 305 --> 320
    line [319, 306]
```

2026-12-02 319 → 2026-12-03 306（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `c1b8a28f6e27` · [字段定义](../../DATASET.md)*
