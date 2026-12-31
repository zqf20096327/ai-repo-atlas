# wjluoxiao/XB_ToolBox

⭐ 525 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**面向 ComfyUI 新手的 142 节点套件，含显存优化与 AMD GPU 支持**

一套 ComfyUI 自定义节点合集（142 个），覆盖参数集中管理、时空分块可视化、分层显存清理（模型卸载到内存/全量释放）、Block Swap、SageAttention、GGUF 加载器，以及长视频分段接力（InfiniteTalk/Wan Animate/SCAIL）、Wan 节点家族重实现、音频与本地 LLM 节点等。README 称其底层内存调度针对原生 AMD GPU 生态做了实验性优化，目标用户是刚接触 ComfyUI 的 AI 新手，通过克隆控制台面板降低复杂工作流的操作门槛。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 142 个节点，涵盖参数管理、显存优化、长视频接力、音频等 13 个区域
- 分层显存清理与 Block Swap，使消费级 GPU 可运行 14B~22B 视频模型
- 时空分块双区可视化面板，辅助理解 VAE/Encoder 分块与重叠
- 官方节点包装器注入清理逻辑且不改底层算法，并自动升级旧 ROCm 命名节点

## 适用场景

- 在显存有限的消费级 GPU 上分段运行大型视频模型工作流
- 把复杂工作流的常用参数集中到一个面板统一调节
- 学习理解 ComfyUI 中 VAE 分块、时间切片与重叠概念
- 制作数字人、分镜短剧等长视频生成工作流

## 场景标签

`图像生成` `视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 481 --> 529
    line [485, 486, 487, 488, 491, 492, 494, 497, 501, 502, 503, 505, 508, 509, 512, 513, 515, 516, 517, 518, 520, 523, 525]
```

2026-12-01 485 → 2026-12-31 525（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `f5f846d61cb8` · [字段定义](../../DATASET.md)*
