# jiiim/llmenubar

⭐ 27 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jiiim/llmenubar) · [官网](https://llmenubar.app/) · 个人维护

**在菜单栏管理本地推理引擎 Splash 的 macOS 应用**

LLMenuBar 是原生 macOS 菜单栏应用，用于启动、停止和配置单独安装的本地推理引擎，当前支持 Splash 引擎（运行 `splash serve`）。它不内置聊天/终端/日志窗口，而是打开浏览器聊天页并跳转 Console.app 查看日志；自称开启和关闭窗口并服务模型后内存峰值 65 MB。提供全部 `splash serve` 选项（草稿模型、视觉投影器、LoRA、loop adapter、离线模式等）、OpenAI/Anthropic 端点与 API key 一键复制、密钥存入 Keychain、模型显存适配提示与内存建议表。要求 Apple silicon 与 macOS 26+，引擎需另行安装。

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

- 启动/停止/配置 Splash 引擎，暴露全部 `splash serve` 选项（含 draft model、vision projector、LoRA、loop adapter）
- 一键复制 OpenAI/Anthropic 端点、API key 与模型名，密钥存入 macOS Keychain
- 菜单栏零点击显示生成/预填速度，Suggestions 列表按 Mac 内存提示各量化版本是否装得下
- 无遥测、无更新检查，仅访问 huggingface.co 做模型/token 校验，支持离线模式

## 适用场景

- 在菜单栏管理本地 LLM 推理服务
- 为本地模型提供 OpenAI/Anthropic 兼容端点给自己的客户端/agent
- 在 Apple silicon Mac 上挑选能装进显存预算的 Hugging Face 量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: LLMenuBar is a lightweight, native macOS menu bar app that starts, stops, and configures a local inference engine th
> L15: Splash has its own desktop app. LLMenuBar is a menu bar app that runs `splash serve` instead.
> L35: - macOS 26 or later on an Apple silicon Mac.

## 星数曲线

```mermaid
xychart-beta
    title "jiiim/llmenubar 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1 --> 29
    line [3, 5, 8, 10, 11, 13, 17, 18, 19, 20, 23, 26, 27, 27]
```

2026-11-23 3 → 2026-12-22 27（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6019b6cbc632` · [字段定义](../../DATASET.md)*
