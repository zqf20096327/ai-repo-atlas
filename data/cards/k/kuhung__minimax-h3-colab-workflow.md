# kuhung/minimax-h3-colab-workflow

⭐ 17 · Jupyter Notebook · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/kuhung/minimax-h3-colab-workflow) · [官网](https://kuhung.me) · 个人维护 · 中文 README

**在 Colab L4 上本地运行 MiniMax H3 视频/图像生成的笔记本工作流**

提供一组 Google Colab Jupyter 笔记本工作流，在单张 L4 24GB GPU 上运行 MiniMax H3 开放权重，产出带 32kHz 立体声的 960×544 MP4 视频及 2048×2048 图像生成与指令编辑，不经商业 API。包含文本生成视频、图生视频、首尾帧、多模态参考、三镜头分镜等工作流，附 CLI 批处理脚本、GPU 预检脚本、Colab 用量（CU）成本基准表与 ComfyUI 节点拓扑。限制：T4 GPU 被阻止，需 CC ≥ 8.0；权重使用 MiniMax H3 Community License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 Colab 工作流：T2V、I2V、首尾帧、多模态参考、图像生成/编辑、3 镜头分镜
- 单遍 CFG=1.0 采样与 CUDA 感知量化（int8_convrot / fp8_scaled）
- check_gpu.py 预检阻止不满足 CC 8.0 的 T4 GPU，batch_runner.py 校验 ComfyUI schema
- 提供 Colab MCP 与 CLI 无头批量渲染，支持 Drive 缓存与自动关机

## 适用场景

- 在 Colab 配额内低成本生成 MiniMax H3 视频
- 用首帧锁定商品/主体外观做图生视频
- 多模态参考（图像/视频/音频）驱动视频生成
- 无头批量渲染多镜头视频并缓存到 Google Drive

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3: **Run MiniMax H3 (Video + 32kHz Stereo Audio) & MiniMax-H3-Image on a single Google Colab L4 (24GB) — ~$0.10/min of 
> L22: |**GPU Requirement**|NVIDIA L4 24GB (CUDA CC ≥ 8.0; T4 blocked)|NVIDIA L4 24GB (`stable-diffusion.cpp`)|
> L33: |**Text-to-Video + Audio (`v2.0`)**|Single-pass `CFG=1.0` 8-step Turbo MP4 with stereo audio|Open in Colab|Pre-run 

## 星数曲线

```mermaid
xychart-beta
    title "kuhung/minimax-h3-colab-workflow 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 18
    line [4, 5, 7, 8, 9, 10, 11, 12, 15, 16, 17, 17]
```

2026-12-02 4 → 2027-01-01 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `78761409263d` · [字段定义](../../DATASET.md)*
