# scumble-app/scumble

⭐ 199 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/scumble-app/scumble) · [官网](https://scumble-app.github.io/scumble/) · 个人维护

**AI 原生桌面图像编辑器：选区提示生成图层**

基于 Electron 的桌面图像编辑器，围绕 AI 模型组织编辑流程：框选区域并写提示词，生成结果以独立图层返回并自动做色彩匹配，可继续遮罩、混合、滤镜与导出（PSD/OpenRaster）。渲染路径：自有 ComfyUI（本地/远程，需 Inpaint Canvas 节点包）、Comfy Cloud 或直接使用 BFL/OpenAI/Google/fal 等服务商 API key。内置本地模型承担对象选择、背景移除、深度图等。版本 0.1.x，作者声明功能未全部端到端测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次生成结果作为独立图层返回，带边缘淡入与色彩匹配滑杆
- 支持自有 ComfyUI、Comfy Cloud 与多家服务商 API key 三种渲染路径
- 全部功能暴露为命令，构成含 135 个工具的 MCP 服务器供 agent 驱动
- PSD/OpenRaster 分层导出，Rust 内核瓦片引擎支持 15000×10000 像素文档

## 适用场景

- 对图片做局部重绘（inpainting）且每步编辑可回退、可分层导出
- 通过已有 API key 无需自建 ComfyUI 即可生成与编辑图像
- 让 Claude Desktop 等 MCP 客户端以工具形式驱动编辑器操作
- 在自有 ComfyUI 上以配方（recipes）方式调用工作流与 LoRA

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3:  An AI-native image editor for ComfyUI and the models you already use.
> L36: Scumble is a desktop image editor built around AI models. Select part of a picture, or draw boxes on an empty
> L40: and more: a key alone is enough, no ComfyUI needed. It is free software (MIT), runs on Windows today, and is

## 星数曲线

```mermaid
xychart-beta
    title "scumble-app/scumble 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 181 --> 200
    line [182, 184, 187, 188, 190, 191, 192, 193, 196, 198, 199, 199]
```

2026-11-21 182 → 2026-12-18 199（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8bd002d8c4d8` · [字段定义](../../DATASET.md)*
