# yushui2022/Moltskin-Browser

⭐ 2,747 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://moltskin.org/zh/) · 组织维护 · 中文 README

**面向多账号与 AI Agent 的开源反检测指纹浏览器**

基于修补版 Chromium 159 的本地优先指纹浏览器，每个窗口以独立 profile 运行，携带独立的硬件/OS 指纹、Cookie 与代理；提供 C++ 内核指纹隔离（10 个补丁）、SOCKS5/HTTP 代理池与前代理链、批量操作、凭据 Vault 与多窗口同步。AI 部分包括内置 Side Agent、72 个 MCP 工具、CLI 与 Python/Node SDK，可将 Antigravity、Claude Code、Codex、Playwright 等接入隔离 profile。macOS/Windows/Linux 提供安装包，源码可用 uv 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每窗口隔离的 OS/GPU/字体/Canvas/WebAudio 指纹与代理绑定
- 72 个内置 MCP 工具覆盖 profile、代理、页面控制、社交排程
- Python/Node SDK 与 Playwright/browser-use/Stagehand 的 3 行 CDP 接入
- 本地 FastAPI daemon + SQLite/OS Keychain，无云账号无遥测

## 适用场景

- 多账号运营时为每个窗口维护独立指纹与出口 IP
- 给 Claude Code/Codex 等 Agent 分配隔离浏览器 profile 执行任务
- 通过 MCP 工具批量管理页面、Cookie 与社媒发帖排程
- 将独立反检测内核接入 Playwright/Puppeteer 自动化脚本

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: **Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`.
> L42: - **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-appr
> L76: Connect **Antigravity**, **Claude Code**, **Codex**, **DeepSeek Harness (`dsh`)**, **Pi**, **Oh My Pi (`omp`)**, **

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 0 --> 3019
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244, 260, 270, 309, 325, 396, 789, 1038, 2747]
```

2026-12-04 20 → 2026-12-31 2,747（+2,727）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2faff4a94c3e` · [字段定义](../../DATASET.md)*
