# copserotor/jboogx-machine-learner-animatediff-webui

⭐ 47 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/copserotor/jboogx-machine-learner-animatediff-webui) · [官网](https://bamalsolutionsllc.com/dl-center.php?item=jboogx-machine-learner-animatediff-webui) · 个人维护

**Windows 便携版 ComfyUI 风格 AnimateDiff 工作流整合包，开箱即用**

自称 v3.9.3 的 Windows 10/11 x64 预配置独立发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，无需全局 Python 环境或手动编译即可启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点。针对 8–24GB 显存的 NVIDIA RTX GPU 提供低显存量化卸载。安装途径为在线 setup 命令或离线 zip 解压。README 未展示实际截图与具体工作流内容，且含大量多语言搜索关键词堆砌。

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

- 预捆绑 CUDA 12.8/Triton/GGUF-FP8 运行时的 Windows 便携整合包
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 针对 8–24GB NVIDIA RTX GPU 的低显存量化卸载
- 便携目录集中管理 checkpoints、LoRA 与工作流 JSON

## 适用场景

- 在 Windows 上免配置 Python 环境运行 AnimateDiff 生成
- 低显存 NVIDIA GPU 上做量化推理
- 通过 OpenAI 兼容 API 在本地调用生成端点

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **JBOOGX & MACHINE LEARNER ANIMATEDIFF WORKFLOW** is a pre-configured, self-contained Windows 10/11 (`x86_64`) dist
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L20: - **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## 星数曲线

```mermaid
xychart-beta
    title "copserotor/jboogx-machine-learner-animatediff-webui 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 35 --> 187
    line [175, 169, 47]
```

2026-12-02 175 → 2026-12-04 47（-128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `0d4cf65130c4` · [字段定义](../../DATASET.md)*
