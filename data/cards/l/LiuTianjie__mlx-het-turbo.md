# LiuTianjie/mlx-het-turbo

⭐ 4 · Python · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/LiuTianjie/mlx-het-turbo) · [官网](https://liutianjie.github.io/mlx-het-turbo/) · 个人维护 · 中文 README

**在 Apple Silicon 上协同调度 GPU 与 ANE 的本地图像/视频/LLM 推理引擎**

一个运行于 Apple Silicon 的异构推理引擎：将 DiT 与 LLM 层按 Auto-Nash 调度拆分到 Metal GPU 与 CoreML ANE 并行执行，通过统一内存零拷贝与 NVMe 流式读取文本编码器降低峰值内存。其上构建 Picavinci 原生 macOS 应用（.dmg），并提供 Web Studio、OpenAI 兼容 /v1 API、8 工具 MCP server、ComfyUI 节点与 Python SDK。支持 Z-Image-Turbo、Qwen-Image-2.1、FLUX.1、MiniMax-H3 视频及 LLM prefill。要求 Apple Silicon Mac 与 16 GB 以上统一内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Metal GPU 与 CoreML ANE 并行拆分执行 DiT/LLM 层（Auto-Nash 自动调度，本地约 4 秒校准）
- NVMe 流式读取最大 Qwen3-VL-32B 文本编码器，零磁盘写入
- 提供 .dmg 桌面应用、Web Studio、OpenAI 兼容 API、MCP server、ComfyUI 节点与 Python SDK 六种接口
- 支持图像生成、蒙版编辑、24fps 视频加 32kHz 音频联合生成与 LLM prefill 加速

## 适用场景

- 在 16GB 内存的 Apple Silicon Mac 上本地生成图像与视频
- 通过 OpenAI 兼容 API 接入 Open WebUI / LobeChat 等前端
- 在 ComfyUI 工作流或 MCP 客户端中调用本地图像生成
- 为 MLX SwiGLU 模型加速长上下文 prefill

## 场景标签

`图像生成` `推理引擎` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L16: `mlx-het-turbo` splits each heavy DiT and LLM layer across the **Metal GPU and CoreML ANE in parallel** over zero-c
> L18: Built directly on top of this engine is **Picavinci** — our flagship, Apple-notarized native Swift 6 macOS creative
> L101: Requires an **Apple Silicon Mac (`M1–M6+`)** with **16 GB+ Unified Memory**. Xcode is not required.

## 星数曲线

```mermaid
xychart-beta
    title "LiuTianjie/mlx-het-turbo 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1c921b806970` · [字段定义](../../DATASET.md)*
