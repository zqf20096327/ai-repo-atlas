# scumble-app/scumble

⭐ 199 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/scumble-app/scumble) · [官网](https://scumble-app.github.io/scumble/) · 个人维护

**面向 AI 图像修补的桌面编辑器：框选、写提示词、生成分层结果**

一款 GPL-3.0 开源桌面图像编辑器，围绕 AI 模型构建：在图片上框选或在空画布画框并描述内容，生成结果以独立图层返回并做颜色匹配，可继续蒙版、混合、加滤镜，最后才拍扁合并。渲染走用户自己的 ComfyUI（本地或远程）、Comfy Cloud，或直接粘贴各家 API key。全部功能以命令形式暴露为 MCP 服务器（135 个工具），供 Claude Code、Claude Desktop 等 MCP 客户端驱动编辑器。支持 PSD/OpenRaster 分层导出、瓦片引擎处理超大文档。当前版本 0.1.x，作者自述功能未必全部经过端到端测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次生成结果落为独立图层，带颜色匹配滑杆与独立撤销步骤
- 框选+@img1 引用层的位置化提示（FLUX 3 Image、Ideogram 4 等支持）
- 全部功能作为 MCP 服务器暴露，135 个工具可被 Agent 调用
- PSD/OpenRaster 分层导出，Rust 内核瓦片引擎支持 15,000×10,000 文档

## 适用场景

- 对照片做局部重绘、扩图、换脸换物，逐层叠加而不破坏原图
- 用自己的 ComfyUI 工作流作为渲染后端进行图像生成与放大
- 让 Claude Desktop/Code 等 MCP 客户端以工具形式操控编辑器
- 导出带图层的 PSD 供后续修图流程使用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L36: Scumble is a desktop image editor built around AI models. Select part of a picture, or draw boxes on an empty
> L39: remote one), on Comfy Cloud, or through the API keys you may already have for FLUX, GPT Image, Nano Banana, Seedrea
> L77: Every feature is a command, and the commands are an MCP server: *Help › Copy MCP registration* (or, for Claude

## 星数曲线

```mermaid
xychart-beta
    title "scumble-app/scumble 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 181 --> 200
    line [182, 184, 187, 188, 190, 191, 192, 193, 196, 198, 199, 199]
```

2026-11-21 182 → 2026-12-15 199（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6e387ca7cb6d` · [字段定义](../../DATASET.md)*
