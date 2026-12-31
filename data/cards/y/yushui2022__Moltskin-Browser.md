# yushui2022/Moltskin-Browser

⭐ 2,747 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://moltskin.org/zh/) · 个人维护 · 中文 README

**给多账号运营与 AI Agent 用的开源指纹隔离浏览器**

基于修补版 Chromium 159 的本地优先反检测指纹浏览器：每个窗口以独立 profile 运行，拥有各自的硬件/OS 指纹、Cookie、代理与 WebRTC 防泄漏设置。提供代理池粘贴导入、前后置代理链、批量操作、加密凭据 Vault、AdsPower/BitBrowser 导入与本地 API 兼容桥。通过 MCP Server、CLI、pip/npm SDK 将隔离 profile 暴露给 Antigravity、Claude Code、Codex、Cursor、Playwright 等，共 71 个 MCP 工具。本地 FastAPI 守护进程，无云账号与遥测。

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

- 基于 Chromium 159 与 10 个 C++ 补丁的每窗口指纹隔离
- MCP Server 提供 71 个工具，覆盖 profile、代理、页面控制与社媒排期
- 支持 Claude Code、Codex、Cursor、Playwright、browser-use 等通过 CDP 接入
- 本地 FastAPI 守护进程 + SQLite WAL，声明无云账号、无遥测、无付费层

## 适用场景

- 为每个 AI Agent 分配独立指纹与代理的隔离浏览器环境
- 多账号运营中批量管理指纹、代理与凭据
- 通过 MCP 让 Claude Code/Codex 零 GUI 操控浏览器窗口

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: **Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`.
> L34: - **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-appr
> L35: - **100% Local-First & Permanently Free**: FastAPI local daemon on `127.0.0.1` (`23 Modular APIRouters`) backed by 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `082259400e38` · [字段定义](../../DATASET.md)*
