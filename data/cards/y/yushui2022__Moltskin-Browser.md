# yushui2022/Moltskin-Browser

⭐ 396 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**给多账号运营与 AI Agent 用的指纹隔离浏览器**

基于打过 10 个 C++ 补丁的 Chromium 159 的开源反检测指纹浏览器，每个窗口运行在独立 profile 目录中，拥有独立的硬件/OS 指纹、Cookie 与代理。面向多账号人工操作与 AI Agent 场景，内置 FastAPI 本地守护进程提供 REST API、CLI 与 MCP Server（71 个工具），支持导入 API-Key 的多模型切换与带人工审批门的 Side Agent。提供 macOS/Windows/Linux 安装包与源码运行方式，MIT 许可、数据本地存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Chromium 159 的 10 个 C++ 补丁实现逐窗口指纹隔离（40/40 原生能力探针）
- moltskin-mcp MCP Server 提供 71 个工具（profile/代理/页面控制/凭据等）
- 支持 Playwright、browser-use、Stagehand 通过 CDP 接入隔离 profile
- 本地 FastAPI 守护进程 + SQLite WAL + OS Keychain/DPAPI 加密，无云账号

## 适用场景

- 为 Claude Code/Codex/Cursor 等 Agent 提供带独立指纹与代理的浏览器环境
- 电商或社媒多账号的隔离窗口管理与批量操作
- 从 AdsPower/BitBrowser 导入数据并一键迁移
- 通过 MCP 工具让 Agent 自动化页面操作与定时社媒发布

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: **Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`.
> L29: - **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-appr
> L64: - **MCP Server (`moltskin-mcp`)**: `claude mcp add moltskin -- /path/to/Moltskin-Browser/.venv/bin/moltskin-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 433
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244, 260, 270, 309, 325, 396]
```

2026-12-04 20 → 2026-12-26 396（+376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8c2bb9f52121` · [字段定义](../../DATASET.md)*
