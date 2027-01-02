# yushui2022/Moltskin-Browser

⭐ 3,343 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://moltskin.org/zh/) · 个人维护 · 中文 README

**给多账号运营者与 AI agent 的本地反指纹隔离浏览器**

基于补丁版 Chromium 159 的本地优先开源反指纹浏览器：每个窗口以独立 profile 目录运行，各自携带一致的硬件/OS 指纹、cookie 与代理，支持 SOCKS5/HTTP(S) 代理池、前置代理链与 IP 轮换，以及批量操作、加密凭据 Vault 和多窗口同步。同时面向 AI agent 场景：提供 moltskin-mcp MCP 服务器（75 个工具）、CLI、Python/Node SDK，可将 Antigravity、Claude Code、Codex、Playwright 等接入隔离 profile；内置 FastAPI 本地守护进程，无云端账号。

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

- 每窗口独立指纹/cookie/代理的 profile 隔离，10 个 C++ 补丁
- MCP 服务器提供 75 个浏览器操作工具（页面控制、cookie、代理、社媒排程等）
- 代理池解析支持 Clash YAML、curl 命令、端口段，含出口 IP 去重与时区/语言对齐
- mit 提供 pip/npm SDK，3 行代码接入 Playwright/browser-use/Stagehand via CDP

## 适用场景

- 多账号运营中为每个环境分配独立指纹与代理
- 让 Claude Code/Codex 等 agent 在隔离浏览器 profile 中执行自动化任务
- 从 AdsPower/BitBrowser 批量迁移账号数据
- 用 SDK 通过 CDP 驱动隔离浏览器做页面抓取/操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: **Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`.
> L36: - **C++ Kernel Fingerprint Isolation**: Built on Chromium `159.0.8154.113` with 10 orthogonal C++ patches (`43/43` 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `58454634c096` · [字段定义](../../DATASET.md)*
