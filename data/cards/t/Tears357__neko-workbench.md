# Tears357/neko-workbench

⭐ 131 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Tears357/neko-workbench) · 个人维护 · 中文 README

**面向 ComfyUI 创作者的零显存 Windows 桌面工作台**

基于 Electron 的 Windows 桌面端，通过禁用 Chromium GPU 合成实现零显存占用，为本地 ComfyUI 提供工作流管理外壳：内置 4 套开箱即用工作流、社区工作流/配方分享大厅、45,023 条离线模型索引与多源（ModelScope/Hugging Face/Civitai 等）模型下载、反推解析、词库抽卡与漫画工作台，并通过 HTTP/Stdio 暴露 20 个 MCP 工具供 Agent 调用。安装为 Releases 页 Windows 安装包或便携版，也可用 Node.js 20+ 从源码构建；许可为自定义非商业条款，旧版沿用 MIT。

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

- 零显存桌面壳：主进程禁用硬件加速，显存留给 ComfyUI
- 内置 4 套工作流与 30 套历期脱敏低显存工作流
- 6 源模型中心与 45,023 条离线模型收录（来源：小翼）
- 内置 Agent/MCP 双模服务，暴露 20 个闭环工具

## 适用场景

- 在低显存显卡上用桌面端管理 ComfyUI 出图工作流
- 离线检索和下载模型并自动归位到 models 目录
- 通过 MCP 让 Claude Code/Cursor 等 Agent 调用工作流
- 分享和导入社区工作流与 LoRA 配方方案

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: 一个面向 ComfyUI 创作者的轻量级、零显存占用（禁用 Chromium GPU 合成）Windows 桌面工作台，内置 **4 套开箱即用工作流**、**GitHub Releases 自动检查与更新**、**K2-Edit
> L68: 8. **内置 Agent / MCP 接管服务**
> L74: - **直接安装（推荐）**：下载 Releases 页面 中的 `猫猫工作台-Setup-1.6.1.exe` 安装运行（支持覆盖升级自动保留 `preset-pack` 与用户配置，后续新版可在工作台「设置」内一键检测更新）。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `365b6832a0a3` · [字段定义](../../DATASET.md)*
