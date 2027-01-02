# Tears357/neko-workbench

⭐ 148 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Tears357/neko-workbench) · 个人维护 · 中文 README

**给 ComfyUI 创作者的零显存 Windows 桌面工作台**

基于 Electron 的 ComfyUI 桌面端工作台，通过禁用 Chromium GPU 合成实现零显存占用。自动扫描本机 ComfyUI 安装，内置 51 套预设工作流、K2-Editorial 扩展一键安装、6 源模型库与 45,023 条离线模型收录、反推解析、社区配方大厅，以及暴露 20 个工具的内置 Agent/MCP 双模服务。提供 Windows 安装包/便携版与 Arch Linux pacman 包，非商业自定义许可。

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
- 51 套开箱即用内置工作流与 GitHub Releases 自动更新
- 6 源模型库（ModelScope/HF-Mirror/Hugging Face/Civitai/GitHub）与 45,023 条离线模型收录
- 内置 MCP 服务（HTTP + Stdio），暴露 20 个工具，可接入 Claude Code/Cursor 等

## 适用场景

- 低显存电脑上管理 ComfyUI 工作流与出图出视频
- 一键下载归位多平台模型并离线检索模型收录
- 通过 MCP 让 Agent 批量运行工作流与编译提示词
- 分享与载入社区工作流、LoRA 配方与提示词预设

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L16: 一个面向 ComfyUI 创作者的轻量级、零显存占用（禁用 Chromium GPU 合成）Windows 桌面工作台，内置 **51 套开箱即用工作流**、**GitHub Releases 自动检查与更新**、**K2-Edi
> L69:  - 默认在 `http://127.0.0.1:18188/mcp` 提供 Streamable HTTP MCP 服务，并内置零依赖 `mcp-stdio.cjs` 桥接脚本，暴露 **20 个闭环工具**（含 `run_wo

## 星数曲线

```mermaid
xychart-beta
    title "Tears357/neko-workbench 星数(近 13 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 112 --> 150
    line [115, 118, 121, 126, 131, 133, 135, 137, 139, 144, 146, 147, 147]
```

2026-12-20 115 → 2027-01-02 147（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4d3b5b02c96d` · [字段定义](../../DATASET.md)*
