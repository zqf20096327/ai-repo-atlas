# kristofer399/krita-ai-diffusion-cuda-x64

⭐ 181 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/kristofer399/krita-ai-diffusion-cuda-x64) · 个人维护

**为 Windows x64/NVIDIA 用户提供免安装即启的 Krita AI Diffusion 运行包**

该仓库提供 Krita AI Diffusion 的 Windows 10/11 x64 预配置独立发行版：内置 CUDA 12.8、Triton、FlashAttention-2 以及 GGUF/FP8 量化运行时，宣称无需配置全局 Python 环境或手动编译 C++ wheel 即可直接启动。功能包括本地 WebUI 与 OpenAI 兼容 API 端点（127.0.0.1:7860）、低显存显存卸载方案（面向 8-24GB RTX 显卡），以及集中存放 checkpoints、LoRA 与 workflow JSON 的便携目录。安装途径为门户页提供的 setup 命令或下载 .zip 解压运行。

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

- 预捆绑 CUDA 12.8 与 Triton 的即开即用 Windows x64 环境
- GGUF/FP8 低显存量化与显存卸载，面向 8/12/16/24GB RTX GPU
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型/LoRA/workflow 目录组织

## 适用场景

- 在无 Python 环境的 Windows 机器上直接运行扩散模型生成
- 低显存 RTX 显卡上以量化方式本地出图
- 通过本地 OpenAI 兼容 API 端点接入其他工具

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Krita AI Diffusion** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "kristofer399/krita-ai-diffusion-cuda-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 180 --> 190
    line [189, 181]
```

2026-12-02 189 → 2026-12-03 181（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `324b74fe58ea` · [字段定义](../../DATASET.md)*
