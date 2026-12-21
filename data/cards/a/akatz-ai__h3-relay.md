# akatz-ai/h3-relay

⭐ 75 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/akatz-ai/h3-relay) · 个人维护

**ComfyUI 的 MiniMax H3 视频分镜生成工作流节点包**

以 ComfyUI 自定义节点包形式提供 MiniMax H3 分镜生成能力，将源素材准备、窗口规划、历史管理、掩码转换、组装与人工审核拆为独立节点；生成（480p H3 原生）与增强（H3 Ultimate/LTX 2×）和插帧相互分离，用户可在为后期付费前审核每个分镜。提供 Run staged · bounded RAM 分阶段执行，各阶段以磁盘清单保存、按依赖顺序排队，内存需求以单个分镜为界。要求 ComfyUI 0.37.0+，验证环境为 Linux + RTX 4090（24GB）；FastH3/H3 Ultimate 路径为实验性，Windows GPU 推理未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成与增强/插帧分离，支持分镜审核后再做后期
- staged 模式内存以单分镜为界，失败阶段停止后续排队
- 磁盘内容寻址缓存，重跑相同输入直接返回已接受产物
- Character Swap / Person Removal 等基于 LoRA 与 SAM 跟踪的预设工作流

## 适用场景

- 用 ComfyUI 生成多分镜连续 H3 视频
- 先生成 480p 草稿分镜，审核后再做 2× 增强与插帧
- 长序列生成时控制内存占用分段执行

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: H3 Relay provides steerable, resumable MiniMax H3 shot generation for ComfyUI.
> L23: These graphs require ComfyUI 0.37.0 or later. The qualified target is commit

## 星数曲线

```mermaid
xychart-beta
    title "akatz-ai/h3-relay 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-21"]
    y-axis "stars" 59 --> 76
    line [60, 63, 65, 66, 67, 68, 70, 72, 74, 75, 75]
```

2026-11-22 60 → 2026-12-21 75（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fc546568fa79` · [字段定义](../../DATASET.md)*
