# copsecheese/comfyui-portable-triton-sageattention-cuda-x64

⭐ 75 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/copsecheese/comfyui-portable-triton-sageattention-cuda-x64) · [官网](https://befreg.com.py/channel.php?rel=comfyui-portable-triton-sageattention-cuda-x64) · 个人维护

**Windows x64 免安装版 ComfyUI 分发包：预配 CUDA/Triton 即解压运行**

面向 Windows 10/11 x64 的 ComfyUI 预配置独立分发包（v2.9.8），内置 CUDA 12.8、Triton、FlashAttention-2、SageAttention 及 GGUF/FP8 量化运行时，声明无需全局 Python 环境或手动编译 C++ wheel。启动后提供本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，以单文件夹形式组织 checkpoints、LoRA 与 workflow JSON。安装方式为下载 .zip 压缩包解压或使用门户页提供的安装命令，最低 4 GB 内存（推荐 8 GB+），Visual C++ Redistributable 已随包捆绑。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2、SageAttention 的开箱即用环境
- GGUF 与 FP8 低显存量化运行时，覆盖 8/12/16/24 GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式目录统一存放模型、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上不装全局 Python 环境直接运行 ComfyUI
- 低显存 RTX 显卡上以 FP8/GGUF 量化跑生图工作流
- 用便携文件夹随身携带模型与工作流配置

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **ComfyUI Portable Triton & SageAttention Setup** is a pre-configured, self-contained Windows 10/11 (`x86_64`) dist
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "copsecheese/comfyui-portable-triton-sageattention-cuda-x64 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 66 --> 180
    line [171, 164, 75]
```

2026-12-02 171 → 2026-12-04 75（-96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `1f6e19753a84` · [字段定义](../../DATASET.md)*
