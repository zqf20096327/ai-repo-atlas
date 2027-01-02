# lymvista/DeskDive

⭐ 7,588 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lymvista/DeskDive) · [官网](https://deskdive.dev/) · 个人维护 · 中文 README

**给已付费 coding agent 加桌面视与操作能力的 Rust 桌面自动化工具**

用 Rust 编写的桌面自动化工具（单二进制 ≤25 MiB），支持 Linux（X11/Wayland）、macOS（Apple Silicon/Intel）与 Windows。三种用法：通过 `deskdive connect` 让 Claude Code、Codex 等 7 种 coding CLI 获得屏幕读取、点击输入能力；用 `deskdive agent` 启动已装 CLI 并附加桌面工具；用 `deskdive run` 直连本地或云端语音/视觉模型。带 OS 输入钩子的物理接管机制、可排除截图的浮动 HUD、[boundaries] 隐私边界，以及覆盖三平台的黑盒端到端测试。MIT OR Apache-2.0 双许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令将桌面视与操作能力接入 Claude Code、Codex 等 7 种 coding agent，无需新 API key
- 支持 OpenAI Realtime、Gemini Live、Qwen Omni、MiniCPM-o 实时语音模型与任意 OpenAI 兼容端点
- OS 输入钩子物理接管：移动鼠标或按键立即停止自动化并释放按键
- stdio MCP 服务器 + 四 crate 架构，单 Linux 二进制同时支持 X11 与 Wayland

## 适用场景

- 让已有的 Claude Code / Codex 订阅直接操控我的桌面 GUI
- 用实时语音模型通过对话指挥电脑完成操作
- 自动化操作时划定隐私应用与屏幕区域禁区
- Linux Wayland 环境下的桌面 agent 自动化

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L87: 1. **Inside your coding agent**: run `deskdive connect <host>` once. Your agent keeps its own subscription and gain
> L109: |`crates/deskdive-adapters`|Model wire protocols, tool parsing, SQLite memory, stdio MCP, local IPC, config, crede

## 星数曲线

```mermaid
xychart-beta
    title "lymvista/DeskDive 星数(近 16 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 8188
    line [140, 2104, 3115, 3893, 4400, 4955, 5363, 5806, 6099, 6339, 6503, 6661, 7066, 7271, 7457, 7457]
```

2026-12-17 140 → 2027-01-02 7,457（+7,317）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7777d1ec8fdb` · [字段定义](../../DATASET.md)*
