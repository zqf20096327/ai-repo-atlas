# skkut/ComfyUI-skkut-utils

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/skkut/ComfyUI-skkut-utils) · 个人维护

**为 ComfyUI 用户提供一批一体化安装的实用自定义节点**

单仓库集合的 ComfyUI 自定义节点包，一次 git clone 或经 ComfyUI Manager 安装即可获得全部工具，无需构建步骤与配置文件。包含跟随系统深浅色的自动主题切换、任务执行计时器、带 prompt/工作流元数据的压缩 WebP 导出（拖回图片可还原工作流）、分辨率计算器（20 种宽高比预设+兆像素目标）、可选图像输入的缩放节点、可随工作流 JSON 保存文本的预览节点，以及内置 2000+ 风格库的可视化风格选择器。兼容浏览器版与桌面版 ComfyUI。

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

- 一次安装获得全部节点，无构建步骤，零配置启动
- Save Compressed Weppy 将 prompt 与工作流嵌入 WebP 元数据，可拖图还原
- 风格选择器内置 2000+ 风格，支持多选合并或按风格批量出图
- 分辨率计算器提供 20 种宽高比预设与可自定义兆像素目标

## 适用场景

- 让 ComfyUI 界面自动跟随系统深浅色主题
- 导出的图片保存完整工作流元数据以便日后还原
- 按预设宽高比与兆像素精确生成分辨率参数
- 从风格库挑选并组合风格快速构建正负提示词

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: **ComfyUI-skkut-utils** is a single-repo collection of small, practical utilities for ComfyUI. Instead of maintainin
> L20: - **Install once, get everything** — one `git clone` or install from the Comfy Registry, restart, done. No build st
> L24: Compatible with ComfyUI in the browser and the ComfyUI Desktop app, on Windows, macOS and Linux. MIT-licensed.

## 星数曲线

```mermaid
xychart-beta
    title "skkut/ComfyUI-skkut-utils 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-20 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a64f7f207aec` · [字段定义](../../DATASET.md)*
