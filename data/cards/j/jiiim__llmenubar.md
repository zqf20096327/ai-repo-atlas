# jiiim/llmenubar

⭐ 35 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jiiim/llmenubar) · [官网](https://llmenubar.app/) · 个人维护

**macOS 菜单栏应用：启动、停止与配置本地推理引擎 Splash**

LLMenuBar 是原生 macOS 菜单栏应用，用于管理独立安装的本地推理引擎 Splash（运行 splash serve）。它不内置聊天窗口、终端或日志查看器，改为调用浏览器聊天页与系统 Console.app，内存占用约 65 MB。功能覆盖全部 splash serve 选项（草稿模型、视觉投影器、LoRA、离线模式等）、OpenAI/Anthropic 端点复制、模型内存适配估算、Keychain 保管令牌。要求 Apple silicon 与 macOS 26+，经 Homebrew 或 DMG 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 启动/停止/配置本地 Splash 引擎，支持全部 splash serve 选项
- 无内置聊天/终端/日志窗口，内存占用约 65 MB，无 Dock 图标
- 菜单栏实时显示生成与 prefill 速度，一键复制 OpenAI/Anthropic 端点
- 按 Mac GPU 内存限制推荐模型量化档位，令牌存于 Keychain

## 适用场景

- 在菜单栏管理本地 Splash 推理服务的启停与配置
- 为本地运行的 agent 或编辑器提供 OpenAI/Anthropic 兼容端点
- 按 Mac 内存挑选合适的模型量化档位并监控生成速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: LLMenuBar is a lightweight, native macOS menu bar app that starts, stops, and configures a local inference engine th
> L26: - **Your own Splash.** Use Homebrew's `splash`, a source checkout, or Splash.app's runtime. The desktop app does no
> L36: - Splash, installed or built separately: the Splash desktop app, the `splash` command installed with `brew install 

## 星数曲线

```mermaid
xychart-beta
    title "jiiim/llmenubar 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 37
    line [11, 13, 17, 18, 19, 20, 23, 26, 27, 31, 32, 33, 32, 34, 35, 35]
```

2026-12-04 11 → 2027-01-02 35（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d1fc10d3083a` · [字段定义](../../DATASET.md)*
