# Teriks/dgenerate

⭐ 48 · Python · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/Teriks/dgenerate) · [官网](https://dgenerate.readthedocs.io) · 个人维护

**脚本化命令行工具：用扩散模型生成与编辑图像和视频**

dgenerate 提供命令行、Python 库与 Console UI（Tkinter GUI）三种方式，调用 Stable Diffusion、Flux、Wan、LTX 等系列模型完成文生图、图生图、修补、扩散放大、整段视频生成与逐帧动画处理。支持 LoRA、ControlNet、IP Adapter 等组件，通过量化与 GGUF/FP8 检查点在有限显存上运行大模型，内置 VRAM/RAM 管理与缓存。配置可由本地 Qwen 模型根据自然语言请求生成。安装方式包括平台安装向导与各平台手动安装指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SD/SDXL/SD3、Flux、Qwen-Image、Kolors 等多种图像模型的生成与指令编辑
- 支持 LTX、Wan、Hunyuan Video 等整段视频生成与 wan-animate 角色动画
- 内置 shell 脚本语言与 REPL，可组合批量参数生成变体
- 本地 Qwen 模型根据自然语言生成并校验 dgenerate 配置

## 适用场景

- 用文本提示批量生成图像变体
- 从提示词或首帧生成短视频片段
- 对视频逐帧做放大或风格化处理
- 编写脚本化的生成工作流并复用配置文件

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L16: ``dgenerate`` is a scriptable command-line tool (and library) for generating and editing images, generating whole v
> L28: * Text to image, image to image, inpainting, and diffusion-based upscaling with SD 1.5 / 2.x, SDXL, SD3 / SD3.5, St

## 星数曲线

```mermaid
xychart-beta
    title "Teriks/dgenerate 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-03 46 → 2027-01-01 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d3c0a74175aa` · [字段定义](../../DATASET.md)*
