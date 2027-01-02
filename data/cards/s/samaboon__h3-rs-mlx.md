# samaboon/h3-rs-mlx

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/samaboon/h3-rs-mlx) · [官网](https://github.com/samaboon/h3-rs-mlx/releases/latest) · 个人维护

**给 Mac 用户在 Apple Silicon 上本地运行 MiniMax-H3 文生视频/音频引擎**

以 Rust 实现、基于 MLX 的 MiniMax-H3 推理引擎，生成带 32 kHz 立体声的 768p 视频，重度神经网络阶段（文本编码、DiT、VAE、BigVGAN）在 Apple MLX/Metal 上原生运行，采样器与流水线粘合层用 Candle/Rust，Python 依赖为零。直接加载 ComfyUI 检查点，支持 INT8/4-bit SVDQuant 量化、多种预设（turbo/fast/hq）与 low-ram SSD 流式加载，附带 CLI 与内嵌 Web Studio（遥测、任务取消、历史记录、量化按钮）。基准在 M4 Max 36 GiB 上测得；16–24 GB 硬件设计为支持但未经实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 Python：全部神经网络阶段在 Apple MLX/Metal 上原生运行
- low-ram 预设经 SSD 流式加载实现 5.21 GB 峰值内存运行
- 加载 ComfyUI 检查点，支持 INT8 与 4-bit SVDQuant 量化
- 内嵌 Web Studio：遥测、任务取消、量化进度、多预设选择

## 适用场景

- 在 Mac 上离线生成带音频的短视频
- 在 16–24 GB 内存的 Mac 上通过低内存预设生成视频
- 复用已有 ComfyUI 模型文件进行视频生成
- 通过 Web 界面批量尝试不同预设与种子

## 场景标签

`视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: **Standalone zero-Python MiniMax-H3 (768p video + 32 kHz stereo audio) engine in Rust + Apple Silicon MLX** — runs `
> L9: Built on apiplant/h3-rs (a Rust port of ComfyUI's `comfy/ldm/minimax` and `comfy_extras/nodes_minimax_h3.py`, Apache
> L106: - **Pure MLX Neural Stages:** Text encoder (`Qwen3-VL 32B NVFP4 + Vision`), `DiT` (`INT8` & `SvdQ4`), `Fun Control

## 星数曲线

```mermaid
xychart-beta
    title "samaboon/h3-rs-mlx 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `75e2e8b6f3fa` · [字段定义](../../DATASET.md)*
