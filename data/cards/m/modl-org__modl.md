# modl-org/modl

⭐ 30 · Rust · AGPL-3.0 · 推送 2026-11-20 · [GitHub](https://github.com/modl-org/modl) · [官网](https://modl.pedroalonso.net) · 个人维护

**本地 GPU 用户的 AI 图像生成 CLI+Web UI 工具箱**

单二进制 Rust 工具与 Web UI，覆盖模型拉取、LoRA 训练与图像生成全流程：内容寻址存储避免重复下载，按 VRAM 自动选择 fp16/fp8/量化模型变体，内置 ComfyUI/A1111 模型目录扫描与符号链接共享，支持 33 个模型（Flux/Z-Image/Qwen Image/SDXL 等）、70+ ControlNet 类组件，并可通过 Vast.ai 按小时租用 GPU 完成训练与生成。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令完成 LoRA 训练（基于 ai-toolkit，含自动打标与数据集准备）
- 内容寻址模型存储，与 ComfyUI/A1111 通过符号链接共享模型
- 按 VRAM 自动选择模型变体，8GB 显存亦可运行
- --pod 通过自有 Vast.ai API key 租用 GPU 训练/生成，SSH 直连无托管服务

## 适用场景

- 在自己的 GPU 上一站式下载模型并生成图像
- 用一文件夹照片训练个人产品/人像 LoRA
- 与已有 ComfyUI/A1111 安装共享模型文件避免重复下载
- 无本地大显存时按小时租 GPU 训练大模型 LoRA

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Train LoRAs and generate images on your own GPU.** Web UI + CLI. Managed runtime. It just works.
> L17: **No glue code.** One binary handles model downloads, dependency resolution, image generation, LoRA training, and o
> L110: 33 models across 11 families. See the full comparison at **modl.pedroalonso.net/guides/model-comparison**.

## 星数曲线

```mermaid
xychart-beta
    title "modl-org/modl 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-22", "2026-12-25"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-26 28 → 2026-12-25 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e670cd8c99f9` · [字段定义](../../DATASET.md)*
