# jiiim/llmenubar

⭐ 32 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jiiim/llmenubar) · [官网](https://llmenubar.app/) · 个人维护

**管理本地 Splash 推理引擎的 macOS 菜单栏应用**

轻量的原生 macOS 菜单栏应用，用于启动、停止和配置用户另行安装的本地推理引擎（当前支持 Splash），运行 `splash serve` 而非 Splash 桌面应用。暴露全部 splash serve 选项（草稿模型、视觉投影器、LoRA/loop adapter、离线模式等），菜单可常显生成速度、一键复制 OpenAI/Anthropic 端点与 API key，密钥存入 macOS Keychain，无遥测。要求 Apple silicon 与 macOS 26+，引擎与模型需另行获取。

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

- 菜单栏启停并配置本地 Splash 推理引擎，暴露全部 splash serve 选项
- 常显 prefill/generation 速度，无 Dock 图标，内存占用低
- API key 与 Hugging Face token 存于 macOS Keychain，无遥测与更新检查
- 支持 Hugging Face 模型下载状态与按 Mac GPU 内存上限匹配量化版本

## 适用场景

- 在 Mac 上用菜单栏管理本地 Splash 引擎服务
- 搭配浏览器聊天页或自己的 agent/终端应用使用本地模型
- 为私有/受限 Hugging Face 模型配置下载与访问 token

## 场景标签

 · 领域:LLM 基础设施/本地推理

## 证据(README 行号)

> L7: LLMenuBar is a lightweight, native macOS menu bar app that starts, stops, and configures a local inference engine th
> L26: - **Your own Splash.** Use Homebrew's `splash`, a source checkout, or Splash.app's runtime. The desktop app does no
> L36: - Splash, installed or built separately: the Splash desktop app, the `splash` command installed with `brew install 

## 星数曲线

```mermaid
xychart-beta
    title "jiiim/llmenubar 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 34
    line [5, 8, 10, 11, 13, 17, 18, 19, 20, 23, 26, 27, 31, 32, 32]
```

2026-11-26 5 → 2026-12-25 32（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c9f252c5ec4b` · [字段定义](../../DATASET.md)*
