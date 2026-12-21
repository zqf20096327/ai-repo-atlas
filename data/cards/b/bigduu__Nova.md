# bigduu/Nova

⭐ 27 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/bigduu/Nova) · [官网](https://bigduu.github.io/Pavilion/) · 个人维护 · 中文 README

**Rust 编写的 computer-use MCP 服务器：让 MCP agent 操作真实桌面**

单一 Rust 二进制、无需 Python 运行时，为 Claude Desktop、Cursor、Codex 等 MCP 客户端提供 macOS 与 Windows 的截图、原生 OCR、键盘鼠标输入、剪贴板、窗口控制及 Accessibility/UIA 操作。采用“先读后点”机制：读取 AX/UIA 控件树与逐窗口截图，点击坐标在截图像素空间计算后映射回屏幕。内置 Model center 支持自定义 OpenAI 兼容 API、本地模型下载与校验，并提供浮动桌面助手、语音输入与 nova agent 工具规划（含逐操作确认）。本地模型不支持 nova agent 的工具规划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Accessibility/UIA 优先的桌面控制，拒绝过期快照，batch_actions 上限 64 步
- 本地模型管理：下载、断点续传、SHA-256 校验，Qwen/Dexter/VLX 本地推理预览
- 离线 Whisper 语音输入（需 --features local-speech 并自备 ggml 模型）
- nova agent 支持 --list-tools 检视工具、--execute 逐步确认执行

## 适用场景

- 让 MCP 客户端在真实 Mac/Windows 应用上执行点击、输入与窗口操作
- 本地运行小模型做窗口控件定位与目标校验预览
- 通过浮动助手用自然语言启动应用或搜索
- 用 nova agent 以自然语言查询日历等已接入的 MCP 服务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let any MCP agent use your real Mac or Windows apps.** Nova is a single Rust
> L6: binary, with no Python runtime, that gives Claude Desktop, Cursor, Codex, Claude
> L8: clipboard access, window/app control and Accessibility/UIA actions on macOS and

## 星数曲线

```mermaid
xychart-beta
    title "bigduu/Nova 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 24 --> 29
    line [25, 26, 28, 27, 27]
```

2026-11-22 25 → 2026-12-21 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 low · 依据 README sha `b7c02fd91604` · [字段定义](../../DATASET.md)*
