# alaintural/synctile-h3

⭐ 32 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/alaintural/synctile-h3) · [官网](https://pixedi.com/lab/minimax-h3-4k-synctile) · 个人维护

**ComfyUI 节点：将 MiniMax H3 视频分块精修升格至 1080p/2K/4K**

为 MiniMax H3 开源视频模型提供分块无缝放大的 ComfyUI 节点与工作流：先用 latent upscaler 放大潜变量，重叠分块在每步采样后混合，一次解码输出视频。包含四个节点（精修、流式保存、VAE 设置、管道保存）、1080p/2K/4K 工作流 JSON 与 API 格式；时间窗口与流式保存使 VRAM/RAM 不随时长增长。安装需 git clone 到 custom_nodes，需自备 MiniMax H3 权重与 latent upscaler 节点。附带 STUDIO 场景文件流水线与 RTX 4090 基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 重叠分块逐步混合，输出无接缝的 1080p/2K/4K 视频
- 时间窗口+流式保存，VRAM/RAM 不随片段时长增长
- 提供 ComfyUI 工作流 JSON 与 API 格式（供脚本调用）
- 低 VRAM 配置下 15 秒 1080p 片段约 11 GB 显存完成

## 适用场景

- 本地把 MiniMax H3 生成的短片升格到 4K
- 在单张 24 GB 显卡上生成较长的高分辨率视频
- 用脚本通过 API 工作流批量处理视频上采样

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L15: MiniMax H3 is an open-weights video model that also generates sound. On a 24 GB card it tops out around 1344 x 768.
> L17: It comes as a ComfyUI node with a ready workflow. SyncTile Studio, a scene-file pipeline for full videos, is descri

## 星数曲线

```mermaid
xychart-beta
    title "alaintural/synctile-h3 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10"]
    y-axis "stars" 12 --> 33
    line [13, 14, 22, 24, 25, 26, 28, 29, 30, 31, 32, 32]
```

2026-11-11 13 → 2026-12-10 32（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b02545676fec` · [字段定义](../../DATASET.md)*
