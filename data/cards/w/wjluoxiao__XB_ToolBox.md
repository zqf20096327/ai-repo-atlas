# wjluoxiao/XB_ToolBox

⭐ 513 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/wjluoxiao/XB_ToolBox) · [官网](https://space.bilibili.com/302329373) · 个人维护 · 中文 README

**面向 ComfyUI 新手的节点套件，简化工作流并优化显存**

一个包含 142 个节点的 ComfyUI 自定义节点套件，覆盖媒体参数管理、显存优化、长视频接力、Wan 视频节点、音频语音处理与本地 LLM 提示等区域。核心机制包括统一参数枢纽、时空分块可视化教学、分级显存清理（卸载至 RAM / 全量释放）、Block Swap 与 GGUF 加载器，定位为帮助 ComfyUI 初学者快速掌握工作流的扩展套件，节点数量直接读取自 NODE_CLASS_MAPPINGS。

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

- 142 个节点，数量直接读取自 NODE_CLASS_MAPPINGS
- 分级显存清理与 Block Swap、GGUF 加载器组合
- 长视频 Param Bus / Relay 接力分段执行
- 面向初学者的时空分块与参数可视化节点

## 适用场景

- 在消费级显卡上分段运行长视频生成工作流
- 用统一参数面板管理图像/视频生成参数
- 为工作流做显存占用预估与模型量化选型
- 音频切片与语音克隆等 ComfyUI 音频处理

## 场景标签

`图像生成` `视频生成` `语音合成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: The primary goal of **XB_ToolBox** is to help AI beginners new to ComfyUI quickly master workflows, making local dep
> L12: - **Extreme VRAM Optimization:** Through "Spatiotemporal Chunk Hijacking", "Dynamic VRAM Offloading for UNet/Checkp

## 星数曲线

```mermaid
xychart-beta
    title "wjluoxiao/XB_ToolBox 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 463 --> 516
    line [467, 469, 470, 471, 473, 475, 479, 481, 482, 483, 485, 486, 487, 488, 491, 492, 494, 497, 501, 502, 503, 505, 508, 509, 512]
```

2026-11-19 467 → 2026-12-18 512（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `b3cf007f4451` · [字段定义](../../DATASET.md)*
