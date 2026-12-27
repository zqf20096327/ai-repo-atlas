# yushui2022/Moltskin-Browser

⭐ 789 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 组织维护 · 中文 README

**为多账号与 AI Agent 提供隔离指纹环境的反检测浏览器**

基于打补丁 Chromium 159 的本地优先 MIT 开源反检测指纹浏览器。每个窗口独立配置目录，含一致的硬件/OS 指纹、cookies 与代理；提供 SOCKS5/HTTP(S) 代理池与时区语言对齐、批量操作、加密凭证 Vault、AdsPower/BitBrowser 导入及本地 API 兼容桥。AI 部分：Side Agent、moltskin-mcp MCP Server（71 个工具）、CLI 与 Playwright/browser-use/Stagehand CDP 集成。提供 macOS/Windows/Linux 安装包及源码运行方式，本地 FastAPI 守护进程，无云端账户。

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

- 每窗口独立指纹、cookies 与代理的隔离配置
- moltskin-mcp 提供 71 个 MCP 工具（配置/代理/页面控制/凭证/调度）
- 兼容 AdsPower/BitBrowser 导入与本地 API 桥
- 本地 FastAPI 守护进程 + SQLite + OS Keychain/DPAPI 加密，无遥测

## 适用场景

- 多账号运营时为每个窗口配置独立指纹与代理
- 给 Claude Code/Codex 等配置隔离浏览器环境
- 从 AdsPower/BitBrowser 批量迁移配置
- 通过 MCP 工具让 Agent 代为操作页面与发布内容

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: **Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`.
> L31: - **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-appr
> L60: ## AI Agents, MCP & Playwright

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 865
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244, 260, 270, 309, 325, 396, 789]
```

2026-12-04 20 → 2026-12-27 789（+769）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f25246c3b961` · [字段定义](../../DATASET.md)*
