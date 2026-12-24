# PBJ-2/tabripple-desktop

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PBJ-2/tabripple-desktop) · 个人维护

**macOS Rust 浏览器：冻结标签页即时可读，并为 AI agent 提供隐藏工作区**

基于 CEF 156、以 Rust 编写的开源 macOS Chromium 浏览器（约 186K LOC，无 Electron/Node.js）。核心机制：将空闲标签页捕获为 0-JS 本地 HTML 副本或整页视觉副本，点击或输入时才重载（Revive Cover 回放点击与按键）；同时提供隐藏 AI 工作区，任何 MCP 或 CLI agent 通过本地 Unix socket 驱动真实 Chromium 窗口并复用已有登录态。限制：实验性 alpha（v0.1.2-alpha），仅支持 macOS 13+ Apple Silicon，无 Widevine DRM、无自动更新、无 Safe Browsing。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 空闲标签页冻结为 0-JS HTML/整页视觉副本，点击前 0 ms 重载阅读
- 隐藏 AI 工作区：MCP stdio + tabripple run CLI，供任意 MCP/CLI agent 驱动真实窗口
- agent 访问走本地 Unix socket（0600，无网络端口），逐程序审批、密码/OTP 字段遮蔽
- 本地存档以 XChaCha20-Poly1305 加密，密钥存于 macOS Keychain

## 适用场景

- 后台保留大量标签页同时降低内存占用
- 让 Claude Code/Codex 等 agent 用已有登录态操作浏览器
- 需要无遥测、可自审计的 Chromium 浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: **TabRipple Desktop** is an open-source macOS Chromium browser written **100% in Rust outside the CEF 156 engine** 
> L15: 2. **Hidden AI Workspaces for Any MCP or CLI Agent** — Claude Code, Codex, Cursor, Windsurf, Antigravity, Gemini CL
> L131: - **macOS 13+ Apple Silicon (`arm64`) only** — no Windows, Linux, or Intel Mac builds.

## 星数曲线

```mermaid
xychart-beta
    title "PBJ-2/tabripple-desktop 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 7
    line [4, 6, 6]
```

2026-12-17 4 → 2026-12-24 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bc36f1494cf3` · [字段定义](../../DATASET.md)*
