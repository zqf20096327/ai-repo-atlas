# yushui2022/Moltskin-Browser

⭐ 3,343 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://moltskin.org/zh/) · 个人维护 · 中文 README

**面向多账号与 AI Agent 的开源反检测指纹浏览器**

基于补丁版 Chromium 159 的本地优先反检测指纹浏览器，MIT 许可。每个窗口运行在独立 profile 目录，拥有各自的 OS/GPU/字体/Canvas 等指纹、Cookie 与代理；提供代理池与前置代理链、批量操作、加密凭据 Vault、多窗口同步与 Excel/CSV/AdsPower 导入迁移。内置本地 FastAPI 守护进程（127.0.0.1），提供 CLI、MCP Server（75 个工具）与 Python/Node SDK，可将隔离 profile 交给 Claude Code、Codex、Cursor、Playwright 等 Agent 使用。三平台提供安装包，也可单独下载内核二进制。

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

- 10 个 C++ 补丁实现每窗口指纹隔离（43/43 原生能力探测）
- 代理池支持 SOCKS5/HTTP、Clash YAML、动态 IP 轮换与地理对齐
- moltskin-mcp 提供 75 个 MCP 工具，含页面控制与社交排程
- 提供独立 Chromium 内核二进制，可经 --moltskin-* 参数接入 Playwright/Puppeteer

## 适用场景

- 管理多个账号的隔离浏览器环境与代理
- 给 Claude Code/Codex 等 Agent 分配指纹隔离的浏览器 profile
- 从 AdsPower/BitBrowser 迁移现有多账号配置
- 通过 MCP 工具自动化网页操作与内容发布排程

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: **Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`.
> L40: - **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-appr
> L41: - **100% Local-First & Permanently Free**: FastAPI local daemon on `127.0.0.1` (`23 Modular APIRouters`) backed by 

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 3483
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244, 260, 270, 309, 325, 396, 789, 1038, 2747, 3169, 3169]
```

2026-12-04 20 → 2027-01-02 3,169（+3,149）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2a31dda7702a` · [字段定义](../../DATASET.md)*
