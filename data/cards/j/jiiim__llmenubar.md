# jiiim/llmenubar

⭐ 35 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jiiim/llmenubar) · [官网](https://llmenubar.app/) · 个人维护

**macOS 菜单栏应用：启动、停止、配置本地推理引擎 Splash**

LLMenuBar 是一个原生 macOS 菜单栏应用，用于启动、停止和配置由用户单独安装的本地推理引擎（当前支持 Splash，运行 `splash serve`）。与 Splash 桌面应用相比，它不内置聊天窗口、终端与日志查看器，聊天页面在浏览器打开，日志跳转 Console.app；提供全部 `splash serve` 选项配置（草稿模型、视觉投影器、离线模式等）、OpenAI/Anthropic 端点一键复制、密钥存入 macOS Keychain、Hugging Face 模型下载状态与显存占用估算、以及模型量化适配内存的 Suggestions 列表。需 Apple silicon 与 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单栏启动/停止/配置 Splash 推理引擎，支持全部 `splash serve` 选项
- 无 Dock 图标、零点击展示生成速度，内存峰值 65 MB
- API 密钥与 Hugging Face token 存入 macOS Keychain，无遥测
- 模型 Suggestions 列表按 Mac GPU 内存上限判定各量化版本是否放得下

## 适用场景

- 在菜单栏管理本地大模型推理服务，用浏览器或自己的 agent 连接
- 为 OpenAI/Anthropic 兼容端点快速复制配置给客户端
- 在 Apple silicon Mac 上评估某量化模型能否装进 GPU 内存

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: LLMenuBar is a lightweight, native macOS menu bar app that starts, stops, and configures a local inference engine th
> L15: Splash has its own desktop app. LLMenuBar is a menu bar app that runs `splash serve` instead.

## 星数曲线

```mermaid
xychart-beta
    title "jiiim/llmenubar 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 8 --> 37
    line [10, 11, 13, 17, 18, 19, 20, 23, 26, 27, 31, 32, 33, 32, 34, 35]
```

2026-12-03 10 → 2027-01-01 35（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c4ec26f648ad` · [字段定义](../../DATASET.md)*
