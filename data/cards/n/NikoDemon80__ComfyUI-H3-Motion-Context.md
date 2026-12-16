# NikoDemon80/ComfyUI-H3-Motion-Context

⭐ 1,521 · Python · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) · 个人维护

**ComfyUI 节点包：衔接 MiniMax H3 视频片段使运动与音频跨接续**

一组 ComfyUI 自定义节点，用于把 MiniMax H3 生成的视频片段串联起来，使运动和音频在接缝处延续。核心机制：从上一片段的 latent 直接切出尾部帧（不经像素解码-重编码），避免色彩漂移与柔化；携带音频窗口以接缝为终点向前回溯，使模型延续原音轨而非重写相似音轨。提供 Trim、Save/Load Latent、Seam Probe、Chain Upscale 等节点与 Chain 队列按钮。要求 ComfyUI 0.34.0+，启动时对 ComfyUI 代码做布局检查，假设不成立则拒绝运行。安装方式为放入 custom_nodes 目录后重启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 latent 直接切帧传递，避免像素往返导致的漂移与柔化
- 音频以接缝为终点回溯携带，实现音轨真实延续
- masked/pinned 两种 hold 模式与 Geiru drop 末帧剔除
- 启动时校验 ComfyUI 代码布局，不匹配即拒绝运行并说明

## 适用场景

- 用 MiniMax H3 生成长段连续运动与声音的视频
- 在 ComfyUI 中逐段生成并保持镜头间连贯
- 对已完成的片段链做整体放大而不重开接缝

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Chain MiniMax H3 clips so motion and sound keep going across the cut.
> L15: Requires ComfyUI 0.34.0 or newer, which is where H3 gained arbitrary

## 星数曲线

```mermaid
xychart-beta
    title "NikoDemon80/ComfyUI-H3-Motion-Context 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1357 --> 1534
    line [1371, 1374, 1373, 1377, 1380, 1385, 1390, 1392, 1396, 1400, 1441, 1451, 1459, 1463, 1472, 1478, 1487, 1498, 1512, 1513, 1515, 1517, 1516, 1520]
```

2026-11-17 1,371 → 2026-12-16 1,520（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `0f716acdc6b6` · [字段定义](../../DATASET.md)*
