# Tears357/neko-workbench

⭐ 131 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Tears357/neko-workbench) · 个人维护 · 中文 README

**零显存占用的 ComfyUI Windows 桌面工作台，面向 AI 绘画创作者**

基于 Electron 的 ComfyUI 桌面端工作台，通过禁用 Chromium GPU 合成实现零显存占用，为低显存用户把显存留给 ComfyUI。内置 4 套开箱工作流、45,023 条离线模型收录、Prompt Forge 词库、反推解析、社区工作流/配方分享大厅（GitHub + Cloudflare 双源）。另内置 Agent/MCP 双模服务，暴露 18 个工具供外部 agent 接管。仅提供 Windows 安装包与便携版，源码构建需 Node.js 20+；采用自定义非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零显存桌面壳：禁用硬件加速，GPU 显存留给 ComfyUI
- 内置 4 套开箱即用工作流与 30 套历期公开工作流
- 接入 6 源模型中心与 45,023 条离线模型收录
- 内置 Agent/MCP 服务（HTTP + Stdio），暴露 18 个闭环工具

## 适用场景

- 在低显存显卡上管理并运行 ComfyUI 生图工作流
- 从多个模型源检索下载并自动归位到 models 目录
- 通过 MCP 让 Claude Code / Cursor 等 agent 接管出图任务
- 浏览与分享社区工作流、LoRA 配方和提示词预设

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: 一个面向 ComfyUI 创作者的轻量级、零显存占用（禁用 Chromium GPU 合成）Windows 桌面工作台，内置 **4 套开箱即用工作流**、**GitHub Releases 自动检查与更新**、**K2-Edit
> L64: 7. **内置 Agent / MCP 接管服务**
> L65:  - 默认在 `http://127.0.0.1:18188/mcp` 提供 Streamable HTTP MCP 服务，并内置零依赖 `mcp-stdio.cjs` 桥接脚本，暴露 **18 个闭环工具**（含 `run_wo

## 星数曲线

```mermaid
xychart-beta
    title "Tears357/neko-workbench 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 114 --> 132
    line [115, 118, 121, 126, 131]
```

2026-12-20 115 → 2026-12-24 131（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6cd6489dbf5e` · [字段定义](../../DATASET.md)*
