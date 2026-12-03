# saul2955/stable-video-diffusion-image-to-video-webui

⭐ 174 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/saul2955/stable-video-diffusion-image-to-video-webui) · 个人维护 · 中文 README

**Windows 便携版图生视频分发包：本地 WebUI 与 API 一键启动**

一个预配置、自包含的 Windows 10/11 (x64) 分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，用于本地运行 Stable Video Diffusion 图生视频，无需全局 Python 环境或手动编译 C++ wheel。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型检查点、LoRA 与工作流 JSON 集中在单一便携目录。安装方式为 Release 页面的 setup 命令或下载 zip 解压，配置位于 config/settings.json。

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

- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 捆绑 CUDA 12.8、Triton、FlashAttention-2、GGUF/FP8 量化运行时
- 针对 8GB/12GB/16GB/24GB NVIDIA RTX 显卡的低显存量化卸载
- 检查点、LoRA、工作流 JSON 统一存放的便携目录

## 适用场景

- 在 Windows 本地把单张图片生成视频
- 通过 OpenAI 兼容 API 在本地调用图生视频能力
- 低显存显卡上用量化方案运行视频生成

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Stable Video Diffusion Image-to-Video** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "saul2955/stable-video-diffusion-image-to-video-webui 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 173 --> 181
    line [180, 174]
```

2026-12-02 180 → 2026-12-03 174（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `2fa8cdeb5e6b` · [字段定义](../../DATASET.md)*
