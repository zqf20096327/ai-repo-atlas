# gvbytes/BlueSki

⭐ 46 · Swift · MIT · 推送 2026-12-27 · [GitHub](https://github.com/gvbytes/BlueSki) · [官网](https://blueski.gvbytes.com) · 个人维护

**macOS/Windows 原生语音桌面助手，经 LLM 驱动电脑操作**

原生实现的桌面语音/文本助手：按住 Option+Space 说出指令，应用可在本地直接执行开应用、滚动、窗口平铺等简单命令，复杂任务则调用所配置的模型（订阅式 CLI、API key 或本地模型）结合 ScreenCaptureKit 屏幕帧队列逐行流式执行动作。提供 Drive/Background/Guide/Dry-run 四种执行模式、敏感信息遮蔽与两级安全检查、15 工具 Rust MCP 服务器，可在 macOS（AppKit/SwiftUI）与 Windows（Rust）运行。macOS 约 9 MB，无 Electron、无需 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按住 Option+Space 语音输入，本地命令不经过模型直接执行
- 四种执行模式：Drive/Background/Guide/Dry-run，含 Esc 双击急停
- 内置 15 工具 Rust MCP 服务器，供其他 MCP 客户端复用权限与安全检查
- 屏幕截图发送前遮蔽检测到的密钥与提示注入

## 适用场景

- 用语音或文字让电脑代为点击、输入、开应用和窗口操作
- 无需 API key，通过已登录的订阅式 CLI 驱动任务
- 使用本地模型在离线场景下完成桌面控制
- 让窗口元素高亮标注并解答屏幕上的问题而不实际点击

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Talk or type, and your computer does the work. A small native assistant for macOS (~9 MB, Swift and Rust) and Windo
> L23: It sits under your notch (or top center) as a small orb. Hold **Option + Space**, say what you want, and let go. Si
> L67: - **Subscription CLIs (no API key):** Codex (`codex app-server`), Antigravity (`agy acp`), Claude Code (`claude`)

## 星数曲线

```mermaid
xychart-beta
    title "gvbytes/BlueSki 星数(近 9 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 19 --> 48
    line [21, 22, 24, 25, 26, 27, 42, 44, 46]
```

2026-12-19 21 → 2026-12-28 46（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d48983b2963a` · [字段定义](../../DATASET.md)*
