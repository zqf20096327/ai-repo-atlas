# scumble-app/scumble

⭐ 204 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/scumble-app/scumble) · [官网](https://scumble-app.github.io/scumble/) · 个人维护

**AI 修补桌面图像编辑器：框选加提示词生成色彩匹配图层**

面向需要 AI 图像修补与生成功能的用户的桌面编辑器：框选区域或空白画布上的方框，输入描述，生成结果以独立图层返回并做色彩匹配，可继续遮罩、混合、加滤镜后导出。渲染走本地/远程 ComfyUI（需 Inpaint Canvas 节点包）、Comfy Cloud 或自有 API key（FLUX、GPT Image、Nano Banana、Seedream、Qwen 等）。全部功能以命令暴露为 MCP server（137 个工具），可由 Claude Desktop/Code 等 MCP 客户端驱动；支持 PSD/OpenRaster 分层导出、最多 15,000×10,000 像素文档。当前 0.1.x，作者声明部分功能未经端到端验证。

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

- 每次生成结果以独立图层返回，Match 滑块调整色彩匹配
- MCP server 暴露 137 个工具，Claude Desktop/Code 可直接驱动编辑器
- 仅凭 API key 即可渲染，无需 ComfyUI 或服务器
- PSD/OpenRaster 分层导出，Rust 内核瓦片引擎支持大图

## 适用场景

- 对照片做局部修补、扩图与参考图替换
- 不搭 ComfyUI，仅用各家 API key 出图
- 让 MCP agent 自动化操作图像编辑流程
- 把 AI 生成结果作为图层继续精修并导出 PSD

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L36: Scumble is a desktop image editor built around AI models. Select part of a picture, or draw boxes on an empty
> L79: Every feature is a command, and the commands are an MCP server: *Help › Copy MCP registration* (or, for Claude
> L40: and more: a key alone is enough, no ComfyUI needed. It is free software (MIT), runs on Windows today, and is

## 星数曲线

```mermaid
xychart-beta
    title "scumble-app/scumble 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 187 --> 205
    line [188, 190, 191, 192, 193, 196, 198, 199, 200, 199, 200, 201, 203, 204, 204]
```

2026-12-03 188 → 2027-01-02 204（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `1079a906f941` · [字段定义](../../DATASET.md)*
