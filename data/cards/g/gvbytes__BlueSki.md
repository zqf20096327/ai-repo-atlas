# gvbytes/BlueSki

⭐ 74 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gvbytes/BlueSki) · [官网](https://blueski.gvbytes.com) · 个人维护

**macOS/Windows 语音驱动桌面助手：说一句话让电脑执行操作**

基于 AppKit/SwiftUI、ScreenCaptureKit、Apple Vision 与 Accessibility API 的原生桌面助手，附带 15 工具 Rust MCP server。按住快捷键语音或输入指令，简单操作（开关应用、滚动、窗口分屏、音量）本地直接执行，复杂任务交给所选模型，支持 Drive/Background/Guide/Dry-run 四种模式与三级安全检查，截图前掩码敏感信息。提供 DMG/ZIP/安装包、Homebrew Cask 与源码构建三种安装方式；作者注明部分模型接入尚未实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 订阅 CLI（Codex/Antigravity/Claude Code）、API key（Gemini/OpenAI/OpenRouter）与本地模型（Ollama/LM Studio/vLLM/Apple Intelligence）三类后端
- Drive/Background/Guide/Dry-run 四种执行模式与 Balaned/Strict/Unleashed 安全等级
- 本地语音识别（Apple Speech、Whisper MLX、Parakeet、Moonshine）零云端音频传输
- 内置 15 工具 Rust MCP server 供其他 MCP 客户端复用同一权限与安全检查

## 适用场景

- 语音口述让电脑打开应用、分屏窗口、复制链接
- 复杂桌面操作前用 Dry-run 预览执行计划
- 摄像头场景下本地追踪手指/人脸并悬浮标注

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Talk or type, and your computer does the work. A small native assistant for macOS (~9 MB, Swift and Rust) and Windo
> L23: It sits under your notch (or top center) as a small orb. Hold **Option + Space**, say what you want, and let go. Si
> L67: - **Subscription CLIs (no API key):** Codex (`codex app-server`), Antigravity (`agy acp`), Claude Code (`claude`)

## 星数曲线

```mermaid
xychart-beta
    title "gvbytes/BlueSki 星数(近 13 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 79
    line [21, 22, 24, 25, 26, 27, 42, 44, 46, 67, 71, 74, 74]
```

2026-12-19 21 → 2027-01-02 74（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a65e1dce32cb` · [字段定义](../../DATASET.md)*
