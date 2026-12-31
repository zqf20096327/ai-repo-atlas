# Xmax-AI/XmaxSDK-Unity

⭐ 13 · C# · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Xmax-AI/XmaxSDK-Unity) · [官网](https://platform.xmax.ai/docs) · 组织维护

**Unity 实时交互式视频生成的 SDK：接入 Xmax 模型做低延迟视频变换**

面向 Unity 开发者的 SDK，通过 Xmax 模型实现实时交互式视频生成，覆盖媒体采集、视频流传输、逐帧生成与端上渲染的端到端流程，端到端延迟为数百毫秒量级，模型支持最高 1080p 实时生成。使用前需 Unity 6000.0+、支持 Android ARM64（含 PICO）、Apple Silicon macOS 或 Windows x64（预览），并准备 Xmax API key；以 Unity 包形式分发，桌面端插件需借助 Agora Unity SDK 与 Python 安装脚本安装。Quick Start 示例演示将前置摄像头画面实时转换为参考图角色。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端流程覆盖媒体采集、视频流、逐帧生成与端上渲染
- 端到端延迟数百毫秒，支持最高 1080p 实时生成
- 以 UPM 依赖形式集成到 Unity 项目
- Quick Start 示例：前置摄像头实时转换为参考图角色

## 适用场景

- 在 Unity 应用中接入实时 AI 视频变换
- 基于前置摄像头实时生成虚拟角色
- 在 PICO 等 Android ARM64 设备上构建实时视频交互应用

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: We introduce XmaxSDK, a Unity SDK designed for real-time interactive video generation via Xmax models. XmaxSDK imple
> L27: - Android ARM64 (including PICO), macOS on Apple Silicon, or Windows x64 (preview)
> L36: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Xmax-AI/XmaxSDK-Unity 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-02 14 → 2026-12-31 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e39ca4280216` · [字段定义](../../DATASET.md)*
