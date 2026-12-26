# Neywa-Labs/mlx-vlm

⭐ 6,042 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Neywa-Labs/mlx-vlm) · [官网](https://neywa-labs.github.io/mlx-vlm/) · 组织维护

**在 Mac 上运行与微调多模态大模型的推理库**

基于 Apple 的 MLX 框架构建的视觉语言模型（VLM）推理与微调包，运行在 Apple Silicon Mac 上，支持文本、图像、视频、音频输入。提供 CLI（mlx_vlm.generate/chat）、本地服务器（chat/messages/audio/image/cache/metrics 端点）、Gradio 聊天 UI、Hugging Face 模型转换与量化（RTN/AWQ），以及训练运行管理；另支持思考预算控制与投机解码（DFlash/EAGLE3/MTP 等起草器）。Python 3.10+，MIT 许可，附技能包供编码 agent 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、本地服务器与 Gradio UI 三种推理入口
- Hugging Face 模型转换与量化（bits/group size、RTN/AWQ、混合配方）
- 投机解码支持 dflash/eagle3/mtp 三类起草器
- 附带 agent-skills 包（cli-inference/convert-quantize/training 等 9 个技能）

## 适用场景

- 在 Apple Silicon Mac 本地运行多模态模型的文本/图像生成
- 将 Hugging Face 模型转换为量化 MLX 格式
- 本地微调视觉语言模型并管理训练过程
- 调试本地推理服务器与生成可复现的性能数据

## 场景标签

`多模态` `推理引擎` `微调` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Run and fine-tune multimodal models on Apple Silicon. Text, images, video, and audio in — any out. Built on MLX.
> L131: |`cli-inference`|Run and debug command-line inference (`mlx_vlm.generate`) — text/image/audio inputs and image-gen
> L133: |`convert-quantize`|Convert and quantize Hugging Face models to MLX (`mlx_vlm.convert`) — bits/group size, quant m

## 星数曲线

```mermaid
xychart-beta
    title "Neywa-Labs/mlx-vlm 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5930 --> 6052
    line [5940, 5945, 5947, 5951, 5956, 5957, 5964, 5971, 5976, 5982, 5983, 5996, 5998, 6003, 6010, 6012, 6016, 6019, 6025, 6027, 6028, 6035, 6038, 6042, 6042]
```

2026-11-27 5,940 → 2026-12-26 6,042（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c919fdf954c5` · [字段定义](../../DATASET.md)*
