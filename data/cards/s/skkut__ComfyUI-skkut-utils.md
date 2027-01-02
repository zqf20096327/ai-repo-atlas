# skkut/ComfyUI-skkut-utils

⭐ 21 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/skkut/ComfyUI-skkut-utils) · 个人维护

**ComfyUI 实用节点合集：样式选择、深色模式与图片保存**

面向 ComfyUI 用户的单仓库自定义节点合集，将多个小工具合并为一次安装：2000+ 样式的可视化提示词选择器、跟随操作系统明暗设置的自动深色模式、任务执行计时器、嵌入 workflow 元数据的压缩 WebP 保存（拖回图片可恢复工作流）、本地图片加载预览、分辨率计算器与可选输入的缩放节点。通过 git clone 或 ComfyUI Manager 安装，无构建步骤，除 Weppy 节点外默认零配置。原 Save Compressed Weppy 节点已标记弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2000+ 内置样式的可搜索提示词选择器，支持多选与按样式批量运行
- WebP 保存时嵌入 prompt/workflow 元数据，拖回图片可恢复工作流
- 自动深色模式与任务计时器在 Settings 专区分区开关
- git clone 或 Comfy Registry 一键安装，无构建步骤

## 适用场景

- 为提示词快速挑选并组合 2000+ 风格样式
- 保存生成的图片且保留可恢复的工作流元数据
- 让 ComfyUI 界面主题自动跟随系统明暗模式
- 按宽高比预设和目标百万像素计算生成分辨率

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **ComfyUI-skkut-utils** is a single-repo collection of small, practical utilities for ComfyUI. Instead of maintainin
> L25: Compatible with ComfyUI in the browser and the ComfyUI Desktop app, on Windows, macOS and Linux. MIT-licensed.

## 星数曲线

```mermaid
xychart-beta
    title "skkut/ComfyUI-skkut-utils 星数(近 2 点)"
    x-axis ["2026-12-20", "2027-01-02"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-20 21 → 2027-01-02 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `dab4af16c77b` · [字段定义](../../DATASET.md)*
