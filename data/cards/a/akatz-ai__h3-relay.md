# akatz-ai/h3-relay

⭐ 75 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/akatz-ai/h3-relay) · 个人维护

**ComfyUI 节点包：分阶段生成、审阅并精修 MiniMax H3 视频**

面向 ComfyUI 的自定义节点包，将 MiniMax H3 镜头生成拆分为源准备、窗口规划、历史管理、掩码转换、装配与审阅等独立节点；用户可在 480p 原始生成阶段审阅并重掷镜头，再决定是否运行 H3 Ultimate/LTX 2x 精修与 RIFE 帧插值。提供分阶段有界内存执行模式，按镜头逐个排队任务、以磁盘清单恢复状态，内存占用随单镜头而非序列长度增长。要求 ComfyUI 0.37.0+，测试目标为 Linux 与 RTX 4090（24 GB）；FastH3/H3 Ultimate 路径为实验性，Windows GPU 推理未验证。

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

- 镜头生成与精修分离，原始镜头审阅通过后再付费级精修
- 分阶段 Run staged·bounded RAM 模式，内存占用由单镜头决定
- 内容寻址磁盘缓存与完整性校验清单，失败阶段终止序列
- 提供 Character Swap 与 Person Removal LoRA 工作流

## 适用场景

- 在 ComfyUI 中生成可续写、可审阅的多镜头 H3 视频
- 长序列视频生成时控制内存占用、逐镜头重掷
- 对已审阅的 H3 镜头做 2x 超分与帧插值精修

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: H3 Relay provides steerable, resumable MiniMax H3 shot generation for ComfyUI.
> L23: These graphs require ComfyUI 0.37.0 or later. The qualified target is commit
> L26: on the tested 24 GB GPU. They preserve explicit high-VRAM mode; the tested

## 星数曲线

```mermaid
xychart-beta
    title "akatz-ai/h3-relay 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 59 --> 76
    line [60, 61, 60, 63, 65, 66, 67, 68, 70, 72, 74, 75, 75]
```

2026-11-19 60 → 2026-12-18 75（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2522bf132ac9` · [字段定义](../../DATASET.md)*
