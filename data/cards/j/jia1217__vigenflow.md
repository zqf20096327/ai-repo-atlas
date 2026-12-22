# jia1217/vigenflow

⭐ 39 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/jia1217/vigenflow) · 个人维护

**在 AMD Ryzen AI NPU 上本地运行扩散模型的图像/视频生成工具**

VigenFlow 在 PC 的 CPU 与 NPU 上运行图像与视频扩散模型，提供内置浏览器 UI，提示词与图像保留在本地。功能覆盖文生图、图像编辑（1–10 张参考图）、超分（SeedVR2-3B）与文本/图生视频（带音频）。支持 FLUX.1-schnell、FLUX.2/3 klein、Ideogram、Krea 2、MOSS-Image、Qwen Image、LTX-Video、MiniMax-H3 等模型，权重预转换为 BFP16 格式。提供 Windows/Ubuntu 安装包，无需 Python 或 Docker，另有 Docker/Podman 镜像与 ComfyUI 节点。要求 AMD Ryzen AI 300 系列处理器（XDNA 2 NPU + AVX-512）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 AMD Ryzen AI NPU 上本地运行文生图、图像编辑、超分与视频生成
- 支持 FLUX.1/2/3、Ideogram、Qwen Image、LTX-Video、MiniMax-H3 等 10 余个模型 ID
- 权重预转换为 BFP16 NPU 格式，安装包无需 Python 或 Docker
- 提供 OpenAI 兼容 API、ComfyUI 节点与可选 OpenWebUI 接入

## 适用场景

- 在没有 GPU 云服务的 PC 上本地生成和编辑图像
- 本地生成带音频的短视频（LTX-Video、MiniMax-H3）
- 通过 API 或 ComfyUI 节点把 NPU 图像生成接入工作流

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Create, edit and upscale images, and make short videos, on your own PC with an AMD Ryzen AI NPU.**
> L5: VigenFlow runs on your CPU and NPU, with a browser UI built in. Your prompts and images stay on your PC. The package
> L92: - **Processor:** AMD Ryzen AI 300 series with an XDNA 2 NPU and AVX-512. VigenFlow is tested on the Ryzen AI 9 HX 3

## 星数曲线

```mermaid
xychart-beta
    title "jia1217/vigenflow 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 28 --> 40
    line [29, 30, 31, 32, 35, 38, 39, 39]
```

2026-11-23 29 → 2026-12-22 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `87b08586657a` · [字段定义](../../DATASET.md)*
