# wjluoxiao/XB_ToolBox

⭐ 494 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**面向 ComfyUI 新手的 141 节点套件，含显存优化与 AMD GPU 支持**

一套 ComfyUI 自定义节点（141 个），覆盖统一参数管理、可视化分块教学、显存优化（Block Swap、GGUF 加载器、分层清理）、长视频分段接力、Wan 视频节点家族、本地 LLM 提示词套件等。目标用户是 ComfyUI 初学者，简化本地部署与工作流搭建；特色包括面向原生 AMD GPU 生态的实验性内核优化与消费者级显卡运行 14B~22B 视频模型的显存调度。Wan 模型节点需依赖 ComfyUI-WanVideoWrapper。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 141 个节点，含参数总线、中继节点与镜像控制面板等数据流设计
- 显存优化：Block Swap、GGUF 加载器、官方节点包装器分层清理
- Spatiotemporal Chunk 可视化辅助理解 VAE/时间分块概念
- 本地 LLM 与在线 API 双后端，API key 存于 ComfyUI user 目录

## 适用场景

- 在消费级显卡上分段运行长视频生成工作流避免 OOM
- 统一管理图像/视频生成的常用参数
- 为 Wan 系列视频模型搭建带 VAE tiling 的工作流

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp
> L17: ## 🗺️ What's inside — 141 nodes

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 443 --> 498
    line [447, 450, 451, 454, 455, 460, 461, 465, 467, 469, 470, 471, 473, 475, 479, 481, 482, 483, 485, 486, 487, 488, 491, 492, 494, 494]
```

2026-11-08 447 → 2026-12-08 494（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `0713e392053f` · [字段定义](../../DATASET.md)*
