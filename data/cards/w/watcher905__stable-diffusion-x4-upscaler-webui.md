# watcher905/stable-diffusion-x4-upscaler-webui

⭐ 177 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/watcher905/stable-diffusion-x4-upscaler-webui) · 个人维护

**Windows 便携版 Stable Diffusion X4 放大器 WebUI 分发包**

面向 Windows 10/11 x64 的预配置独立分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动时不依赖全局 Python 环境、无需手动编译 C++ wheel。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，含 checkpoints/LoRA/workflow JSON 的便携目录管理。通过发布页的安装命令或离线 zip 解压使用，仅支持 NVIDIA GPU 环境。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免配置便携环境
- GGUF 与 FP8 低显存量化，适配 8-24GB NVIDIA RTX GPU
- 一键启动 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型/LoRA/workflow 目录组织

## 适用场景

- 在 Windows 本地对图像做 X4 放大与生成
- 低显存 RTX 显卡上用量化模型运行 Stable Diffusion
- 同时需要 WebUI 和本地 API 端点的工作流

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13: **stable-diffusion-x4-upscaler** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled 
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "watcher905/stable-diffusion-x4-upscaler-webui 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 176 --> 184
    line [183, 177]
```

2026-12-02 183 → 2026-12-03 177（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `18b8a6b34162` · [字段定义](../../DATASET.md)*
