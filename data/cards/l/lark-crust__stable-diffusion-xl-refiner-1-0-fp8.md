# lark-crust/stable-diffusion-xl-refiner-1-0-fp8

⭐ 207 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lark-crust/stable-diffusion-xl-refiner-1-0-fp8) · 个人维护 · 中文 README

**SDXL Refiner 1.0 的 Windows x64 便携版整合包，本地运行图像精修**

将 stable-diffusion-xl-refiner-1.0 模型打包为自包含的 Windows 10/11 x64 便携发行版，预置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免配置全局 Python 环境即可启动。启动后提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，支持 8-24GB 显存 NVIDIA RTX GPU 的低显存量化推理，checkpoint、LoRA 与 workflow JSON 集中存放在单个便携目录。安装方式为下载 .zip 解压或使用发布页安装命令。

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

- 解压即用的 Windows 便携包，预置 CUDA 12.8/Triton/FlashAttention-2
- GGUF 与 FP8 量化，针对 8-24GB 显存 RTX GPU 做内存卸载优化
- 同时提供本地 WebUI 与 OpenAI 兼容 API 端点
- checkpoint、LoRA、workflow JSON 统一便携目录管理

## 适用场景

- Windows 本地运行 SDXL Refiner 做图像精修
- 低显存显卡上以 FP8/GGUF 量化方式生成图像
- 需要本地 API 端点对接其他工具调用扩散模型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **stable-diffusion-xl-refiner-1.0** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundl
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "lark-crust/stable-diffusion-xl-refiner-1-0-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 206 --> 215
    line [214, 207]
```

2026-12-02 214 → 2026-12-03 207（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `6c54b324710a` · [字段定义](../../DATASET.md)*
