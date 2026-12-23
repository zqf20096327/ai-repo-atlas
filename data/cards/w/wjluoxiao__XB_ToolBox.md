# wjluoxiao/XB_ToolBox

⭐ 516 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**面向 ComfyUI 新手的 142 节点套件，专注显存优化与 AMD GPU**

一套 ComfyUI 自定义节点（142 个），目标用户是刚接触 ComfyUI 的 AI 初学者。机制上包含：统一参数枢纽（图像/视频参数集中设置）、可视化分块教学节点（VAE/时序分块预览）、镜像克隆控制台（把复杂工作流节点克隆为统一面板），以及显存优化（时空分块劫持、UNet/Checkpoint 动态卸载、三级清理策略），使消费级显卡可运行 14B~22B 的 3D-DiT 视频模型。节点数直接读取自 NODE_CLASS_MAPPINGS。Wan 官方模型/采样器/VAE 节点仍来自 ComfyUI-WanVideoWrapper，部分节点为图内成员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 142 个节点，覆盖参数管理、显存优化、长视频接力、音频、本地 LLM 提示等区域
- 官方采样器/VAE 包装节点注入三级显存清理（不清理/卸载显存/卸载全量+GC）
- Param Bus + Relay 节点将长视频任务拆为分段接力，缓解单次 OOM
- VRAM 计算器按 FP8/GGUF 量化预测 WAN/LTX 模型显存占用

## 适用场景

- 在 AMD 消费级显卡上本地部署并运行大型视频生成模型
- 为 ComfyUI 初学者提供参数集中设置与分块可视化学习
- 把两分钟级别数字人/说话头视频拆段接力生成避免 OOM
- 搭建带配音、字幕气泡、频谱图的视频工作流

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp
> L24: |🎥 Wan node family|24|I2V, first/last frame, VACE, Fun, Camera, Phantom, HuMo, SCAIL, Dancer, Sound, InfiniteTalk —

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 469 --> 520
    line [473, 475, 479, 481, 482, 483, 485, 486, 487, 488, 491, 492, 494, 497, 501, 502, 503, 505, 508, 509, 512, 513, 515, 516]
```

2026-11-24 473 → 2026-12-23 516（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e3c44af165de` · [字段定义](../../DATASET.md)*
