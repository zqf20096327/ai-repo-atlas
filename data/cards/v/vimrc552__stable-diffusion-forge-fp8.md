# vimrc552/stable-diffusion-forge-fp8

⭐ 70 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/vimrc552/stable-diffusion-forge-fp8) · [官网](https://covenantunion.com/repo-dist.php?tool=stable-diffusion-forge-fp8) · 个人维护

**给 Windows 用户的 Stable Diffusion Forge 免配置整合包下载**

一个预配置的 Windows 10/11 (x64) Stable Diffusion Forge 独立发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免去全局 Python 环境冲突和 C++ wheel 手动编译。启动后提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与 workflow JSON 集中放在可移植目录中。面向低显存 NVIDIA RTX 显卡（8GB–24GB）用户，通过 Release 页面的 setup 命令或离线 .zip 安装。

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

- 预捆绑 CUDA 12.8/Triton/FlashAttention-2 的免安装 Windows x64 环境
- GGUF 与 FP8 量化支持 8GB–24GB 显存的内存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 服务器
- 模型/LoRA/workflow 集中的可移植目录结构

## 适用场景

- 低显存显卡上本地运行 Stable Diffusion Forge
- 不想配置 Python 环境的 Windows 用户一键部署
- 本地 API 端点对接自动化生图流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Stable Diffusion Forge** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with C
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "vimrc552/stable-diffusion-forge-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 62 --> 158
    line [150, 140, 70]
```

2026-12-02 150 → 2026-12-04 70（-80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `21214566ab27` · [字段定义](../../DATASET.md)*
