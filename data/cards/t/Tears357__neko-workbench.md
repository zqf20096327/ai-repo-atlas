# Tears357/neko-workbench

⭐ 135 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Tears357/neko-workbench) · 个人维护 · 中文 README

**给 ComfyUI 创作者的零显存 Windows 桌面工作台**

基于 Electron 的 Windows 桌面端，通过禁用 Chromium GPU 硬件加速实现零显存壳层，把显存留给 ComfyUI 本体。内置 4 套开箱工作流、K2-Editorial 扩展一键安装、工作流反射与 Subgraph 展平、45,023 条离线模型收录、Prompt Forge 词库、本地反推解析，以及暴露 20 个工具的 Agent/MCP 双模服务（HTTP + Stdio）。通过 GitHub Releases 自动更新分发，非商业许可。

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

- 零显存 Electron 壳层（禁用硬件加速），支持主题与系统浅色/深色同步
- 内置 4 套工作流与 30 套脱敏历史工作流（workflows/ 目录）
- 45,023 条离线模型收录与 6 源模型下载中心（ModelScope/HF-Mirror/Civitai 等）
- 内置 MCP 服务（HTTP + Stdio）暴露 20 个闭环工具

## 适用场景

- 低显存电脑上通过桌面端管理 ComfyUI 出图流程
- 导入/调序/分享工作流与 LoRA 配方方案
- 通过 MCP 让外部 Agent 接管批量出图与编译任务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: 一个面向 ComfyUI 创作者的轻量级、零显存占用（禁用 Chromium GPU 合成）Windows 桌面工作台，内置 **4 套开箱即用工作流**、**GitHub Releases 自动检查与更新**、**K2-Edit
> L68: 8. **内置 Agent / MCP 接管服务**

## 星数曲线

```mermaid
xychart-beta
    title "Tears357/neko-workbench 星数(近 7 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 113 --> 137
    line [115, 118, 121, 126, 131, 133, 135]
```

2026-12-20 115 → 2026-12-26 135（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `149245c8c7db` · [字段定义](../../DATASET.md)*
