# MehranMarxian/OpenLayer

⭐ 69 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/MehranMarxian/OpenLayer) · [官网](https://mehran-ahmadi.com/OpenLayer/) · 个人维护

**把本地 ComfyUI 生成结果带回 Photoshop 图层的免费插件**

面向 Photoshop 用户的 UXP 面板插件，连接本机 ComfyUI 服务器：提供文本生成图像、指令编辑、局部重绘、扩图、放大、去背景、文字选区、深度/线稿提取等 16 个工具，结果以命名、可编辑的图层形式写回打开的文档，不经云端上传。Setup 提供一键下载 FLUX.2 Klein 模型到 ComfyUI，支持粘贴自定义 workflow 运行，部分生成工具可经 Model Context Protocol 供外部 Agent 驱动。当前为 beta，需 Photoshop 2024+ 与 8 GB 以上显存 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个工具（生成/编辑/重绘/放大/选区/Unflatten 等），结果写回为真实图层
- 本地运行：ComfyUI 在用户机器上执行，不上传图像、无订阅与账号
- Setup 一键下载 FLUX.2 Klein（Apache-2.0）并直接用于 Text to Image
- v0.50 支持粘贴自定义 ComfyUI workflow（普通导出或 API 格式）并校验节点

## 适用场景

- 在 Photoshop 内直接生成或编辑图层，无需把图传到云端
- 把扁平照片拆分回带透明度的多个图层
- 用文字把物体变成活动选区或删除选区中的对象
- 用已有线稿或参考层引导生图与换风格

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  The free, open-source ComfyUI plugin for Photoshop.
> L61: **You need:** Photoshop 2024+ · a local ComfyUI server ·
> L64: **How it fits together:** ComfyUI is a free app that runs AI image models on your own graphics card.

## 星数曲线

```mermaid
xychart-beta
    title "MehranMarxian/OpenLayer 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 54 --> 70
    line [55, 57, 58, 59, 60, 61, 64, 65, 66, 67, 68, 69, 69]
```

2026-11-21 55 → 2026-12-20 69（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1abb11dd0362` · [字段定义](../../DATASET.md)*
