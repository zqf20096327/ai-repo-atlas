# barleybalancer/stable-diffusion-xl-1-0-inpainting-local-ai

⭐ 161 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/barleybalancer/stable-diffusion-xl-1-0-inpainting-local-ai) · 个人维护

**SDXL 1.0 局部重绘模型的 Windows x64 一键便携整合包**

将 stable-diffusion-xl-1.0-inpainting-0.1 模型打包为 Windows 10/11 x64 的自包含便携发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免配置全局 Python 环境与手动编译 C++ wheel。启动后提供 127.0.0.1:7860 的浏览器 WebUI 和 OpenAI 兼容 API 端点，模型、LoRA 与工作流 JSON 存放在单一便携目录。安装方式为在线 setup 命令或下载 .zip 离线压缩包解压。README 未包含使用教程细节。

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

- 免编译免环境冲突的自包含 Windows x64 便携发行版
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 捆绑 CUDA 12.8 / Triton / FlashAttention-2 / GGUF & FP8 运行时
- 针对 8GB–24GB 显存 NVIDIA RTX GPU 的低显存量化卸载

## 适用场景

- 在无 Python 环境的 Windows 机器上本地运行 SDXL 局部重绘
- 通过本地 API 端点把 inpainting 模型接入自己的工具链
- 低显存显卡上以 GGUF/FP8 量化方式生成图像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **stable-diffusion-xl-1.0-inpainting-0.1** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distributio
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "barleybalancer/stable-diffusion-xl-1-0-inpainting-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 160 --> 168
    line [167, 161]
```

2026-12-02 167 → 2026-12-03 161（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `5dfbb3b19b94` · [字段定义](../../DATASET.md)*
