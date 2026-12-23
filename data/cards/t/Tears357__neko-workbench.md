# Tears357/neko-workbench

⭐ 126 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Tears357/neko-workbench) · 个人维护 · 中文 README

**给 ComfyUI 创作者的零显存桌面工作台，管理工作流与模型**

面向 ComfyUI 图像生成创作者的 Windows 桌面壳，通过禁用 Chromium GPU 合成实现零显存占用，把显存留给 ComfyUI。内置 4 套开箱工作流、万能工作流反射与 Subgraph 展平、6 源模型中心（接入 ModelScope/HF-Mirror/Civitai 等）及 45,023 条离线模型索引，提供社区工作流/配方分享大厅、Prompt Forge 词库、本地反推，并通过 HTTP 与 Stdio 双模 MCP 服务暴露 13 个工具供 Agent 调用。提供安装包与便携版，源码构建需 Node.js 20+。许可为自定义非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零显存桌面壳（禁用硬件加速），显存完整留给 ComfyUI
- 内置 4 套工作流与万能工作流反射/Subgraph 展平
- 6 源模型中心与 45,023 条离线模型收录，离线检索零网络开销
- 内置 Agent/MCP 双模服务，暴露 13 个闭环工具

## 适用场景

- 在 6G/8G 显存显卡上运行 ComfyUI 时释放桌面端显存
- 一站式管理多盘模型、工作流与 LoRA 配方
- 通过 MCP 把 ComfyUI 接入 Claude Code/Cursor 等 Agent 工具
- 离线检索和筛选生图/视频模型

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: 一个面向 ComfyUI 创作者的轻量级、零显存占用（禁用 Chromium GPU 合成）Windows 桌面工作台，内置 **4 套开箱即用工作流**、**GitHub Releases 自动检查与更新**、**K2-Edit
> L61:  - 默认在 `http://127.0.0.1:18188/mcp` 提供 Streamable HTTP MCP 服务，并内置零依赖 `mcp-stdio.cjs` 桥接脚本，暴露 13 个闭环工具。

## 星数曲线

```mermaid
xychart-beta
    title "Tears357/neko-workbench 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 114 --> 127
    line [115, 118, 121, 126]
```

2026-12-20 115 → 2026-12-23 126（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ae700db089a` · [字段定义](../../DATASET.md)*
