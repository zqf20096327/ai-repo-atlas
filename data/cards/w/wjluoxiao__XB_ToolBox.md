# wjluoxiao/XB_ToolBox

⭐ 508 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**面向 ComfyUI 新手的节点套件：简化工作流并优化 AMD GPU 显存**

一套包含 141 个节点的 ComfyUI 自定义扩展，覆盖参数集中管理、VRAM 分级清理与卸载、Block Swap、GGUF 加载器、长视频分段接力、Wan 系列视频节点、语音与本地 LLM 提示词节点等。目标是帮助 ComfyUI 初学者更快掌握工作流并简化本地部署；通过时空分块与动态卸载等机制降低大参数视频模型的显存占用，并针对 AMD GPU（ROCm/DirectML）路径提供支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个节点，含参数总线、镜像控制台与硬件面板
- 时空分块劫持与 UNet/Checkpoint 动态显存卸载，支持消费级 GPU 运行 14B~22B 视频模型
- 官方采样器/VAE 包装节点注入三级显存清理，含 ROCm 旧节点自动升级
- 本地 LLM 与在线 API 双后端的提示词增强/反向节点套件

## 适用场景

- 在消费级 AMD GPU 上分段生成超长视频而不触发 OOM
- 新手通过可视化分块面板理解 VAE 分块与时间切片概念
- 用统一参数中枢和镜像面板替代复杂工作流连线
- 在 ComfyUI 内做本地语音克隆与 LLM 提示词优化

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 457 --> 509
    line [461, 465, 467, 469, 470, 471, 473, 475, 479, 481, 482, 483, 485, 486, 487, 488, 491, 492, 494, 497, 501, 502, 503, 505]
```

2026-11-15 461 → 2026-12-14 505（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 low · 依据 README sha `814ceec0207b` · [字段定义](../../DATASET.md)*
