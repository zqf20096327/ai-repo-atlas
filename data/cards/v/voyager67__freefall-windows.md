# voyager67/freefall-windows

⭐ 28 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/voyager67/freefall-windows) · [官网](https://voyager67.github.io/freefall-windows/) · 个人维护

**Windows 桌面语音+屏幕 AI 代理：口述任务自动执行**

Rust + Tauri v2 构建的 Windows 10/11 原生桌面应用，基于上游 macOS 版 freefall 的 v0.3.0 Python brain 与客户端核心移植。通过 push-to-talk 语音或文字下达任务，使用 Windows Graphics Capture 截屏（约 16ms）、UI Automation 读取界面树、SendInput 控制鼠标键盘执行操作。提供 Dry-run/Guide/Background/Drive 四种执行模式、Esc×2 立即中止、风险操作确认横幅，API key 存于 Windows Credential Manager，本地回环通信带 HMAC-SHA256 认证。支持 Gemini Live 全双工语音，需自备 API key 或本地 Ollama。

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

- 语音+屏幕驱动的桌面自动化代理（WGC 截屏、UIA、SendInput）
- 四种执行模式与 Esc×2 kill-switch、风险操作 Allow/Deny 确认
- BYOK 或本地 Ollama 100% 离线运行，密钥存 Windows Credential Manager
- 实现 macOS 上游 v0.3.0 的功能对齐表

## 适用场景

- 口述"打开 Chrome 搜索天气"等任务让代理代为操作
- 在 Dry-run/Guide 模式下只看计划或高亮提示不实际执行
- 用本地 Ollama 在离线环境运行桌面代理

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: *Voice + screen AI desktop agent built with Rust, Tauri v2, and native Win32 APIs. Zero Electron bloat. Works with G
> L37: > *"Open Chrome and search for weather in Mumbai"* — Freefall captures your Windows 11 screen in **\~16 ms**, plans
> L125: |**4 Execution Modes**|Start in **`Dry-run`** (plan only) or **`Guide`** (draw highlights only), or step up to **`

## 星数曲线

```mermaid
xychart-beta
    title "voyager67/freefall-windows 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 29
    line [10, 17, 28]
```

2026-12-24 10 → 2026-12-26 28（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0a78863a16ea` · [字段定义](../../DATASET.md)*
