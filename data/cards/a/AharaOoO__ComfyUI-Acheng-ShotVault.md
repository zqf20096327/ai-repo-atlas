# AharaOoO/ComfyUI-Acheng-ShotVault

⭐ 32 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/AharaOoO/ComfyUI-Acheng-ShotVault) · 个人维护 · 中文 README

**ComfyUI 节点套件：为 MiniMax H3 视频生成做多镜头规划与成片装配**

面向 ComfyUI 的 10 合 1 自定义节点套件，围绕 MiniMax H3 多镜头视频生成流程：交互式分镜规划控制台（支持 &duration& 自动切分、@cut@/@continue@ 标记、9 图 3 音参考槽）、逐镜头循环派发与断点续跑、双向锚点的单镜头重掷（读取下游已交付首帧保持连续性）、镜头接缝修剪与本地修复、以及带 .manifest.json 校验的主片装配（输出 master.mp4 与 DaVinci FCPXML）。通过 git clone 到 custom_nodes 安装，捆绑 ONNX RIFE 后端，支持云端/RunningHub 部署，接口提供中英文切换。接缝修复功能标注为实验性，仅适用于机位与构图不变的延续场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个节点覆盖分镜规划、逐镜头派发、条件构建、修剪、保存与主片装配
- 双向锚点单镜头重掷：对齐 H3 17k+5 latent 网格并自动恢复下游 lineage
- 每次主片导出原子写入 .manifest.json 快照，防止下载过期 MP4
- 捆绑 ~18.5 MB ONNX RIFE 后端，装 onnxruntime 即开箱可用

## 适用场景

- 在 ComfyUI 中用 MiniMax H3 生成多镜头连续短片
- 重掷单个中间镜头而不破坏前后镜头连续性
- 多镜头成片导出到 DaVinci（FCPXML）剪辑
- RunningHub 等 serverless API 上无状态生成并返回装配后 MP4

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Production-Grade ComfyUI Suite for MiniMax H3 Multi-Shot Planning, Lossless Context Continuation, Bidirectional Br
> L45: |`ShotVaultH3Conditioning`|**ShotVault H3 Conditioning**|Builds per-shot MiniMax H3 multimodal conditioning from ac
> L39: A single `git clone` into `ComfyUI/custom_nodes/` registers all **10 author-owned nodes** (`8` ShotVault core nodes

## 星数曲线

```mermaid
xychart-beta
    title "AharaOoO/ComfyUI-Acheng-ShotVault 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 34
    line [8, 9, 11, 12, 13, 18, 22, 23, 25, 26, 28, 31, 32, 32]
```

2026-11-26 8 → 2026-12-25 32（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b7ccfddf5ad4` · [字段定义](../../DATASET.md)*
