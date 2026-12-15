# wasabihu/sessfork

⭐ 46 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/wasabihu/sessfork) · [官网](https://wasabihu.github.io/sessfork/) · 个人维护

**给 AI agent 无打扰复用 Chrome 登录态的 MCP 浏览器工具**

sessfork 将本机 Chrome/Edge/Brave/Arc 的登录态（Cookies 与 LocalStorage）以无锁快照方式复制到 Playwright storageState，并在后台启动无头 MCP 浏览器（sessfork-browser），避免 AI 编码代理直接操作用户主 Chrome 窗口导致窗口抢焦点与标签切换。纯 Python 标准库实现（>=3.9），通过 macOS CommonCrypto/Linux openssl 解密 Cookie，内置 LevelDB 读取器；可选 Rust CDP MCP、Profile Vaults 与本地 serve-api。通过 install.sh 自动检测已装的 AI 工具并注册 MCP 服务器，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令将 Chrome 登录态快照为 Playwright storageState（0600 权限）
- 后台无头 MCP 浏览器，自动注册到已安装的 AI 工具
- 可选 ~1.6 MiB 纯 Rust CDP MCP（26 个工具，无 Node.js）
- 支持 Cookie 与 LocalStorage 双层认证状态

## 适用场景

- 让 AI agent 用我已登录的 GitHub 会话在后台检查 PR 与通知
- 在不复制整个 Chrome 配置文件的情况下做登录后爬取
- 处理存 token 在 localStorage 的 SPA 应用

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Fork live Chrome auth sessions (Cookies + LocalStorage) into headless AI agent browsers — zero window focus theft,
> L22: `sessfork` decouples **your UI viewport** from **browser auth state** in a single command: it takes lock-free snaps
> L45: Auto-detects installed AI tools (**Antigravity**, **Claude Code**, **Cursor**, **OpenCode**, **Gemini CLI**, **Work

## 星数曲线

```mermaid
xychart-beta
    title "wasabihu/sessfork 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15"]
    y-axis "stars" 1 --> 51
    line [5, 8, 27, 29, 34, 35, 36, 37, 38, 39, 46, 47, 46, 46]
```

2026-11-22 5 → 2026-12-15 46（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `e6d35abdbb3b` · [字段定义](../../DATASET.md)*
