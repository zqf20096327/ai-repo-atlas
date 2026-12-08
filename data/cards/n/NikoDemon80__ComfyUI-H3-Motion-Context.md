# NikoDemon80/ComfyUI-H3-Motion-Context

⭐ 1,498 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) · 个人维护

**ComfyUI 节点包：串联 MiniMax H3 片段使动作与音频跨接续**

一组 ComfyUI 自定义节点，用于把多段 MiniMax H3 生成片段串联为连续视频：从上一片段 latent 直接切尾帧传递，避免解码-缩放-再编码造成的色彩漂移；携带窗口以接缝为终点回溯读取已播放音频，使声音真正延续而非重写。提供 masked/pinned 两种承接方式、Geiru drop 末帧剔除、Save/Load Latent 跨运行传帧、Seam Probe 接缝检测与 Chain Upscale 链上放大。需 ComfyUI ≥0.34.0，将文件夹放入 custom_nodes 即安装，不修改 ComfyUI 本体。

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

- latent 直切尾帧传递，避免像素往返带来的色彩漂移与软化
- 音频携带窗口以接缝为终点回溯，实现原声延续而非相似重写
- masked（Roycho/seitanism MultiRef 方法）与 pinned 两种承接模式
- Chain 节点提供 Run/Approve/Chain/Reset/Clear 的链式生成控制

## 适用场景

- 用 MiniMax H3 生成长镜头连续视频，动作与配乐跨片段不中断
- 对已生成的片段链做统一放大而不重开接缝
- 逐段人工审核生成片段（Approve/Re-roll）后再续链

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Chain MiniMax H3 clips so motion and sound keep going across the cut.
> L53: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "NikoDemon80/ComfyUI-H3-Motion-Context 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1347 --> 1499
    line [1359, 1363, 1365, 1366, 1368, 1369, 1370, 1371, 1374, 1373, 1377, 1380, 1385, 1390, 1392, 1396, 1400, 1441, 1451, 1459, 1463, 1472, 1478, 1487, 1487]
```

2026-11-08 1,359 → 2026-12-08 1,487（+128）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dbc0ab844e04` · [字段定义](../../DATASET.md)*
