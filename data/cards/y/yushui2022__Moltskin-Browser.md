# yushui2022/Moltskin-Browser

⭐ 396 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**给多账号运营与 AI Agent 用的反检测指纹浏览器**

基于打过 10 个 C++ 补丁的 Chromium 159 构建的开源反检测指纹浏览器，每个配置文件拥有独立硬件/Canvas/WebGL/WebRTC 指纹、独立 Cookie 与代理，可用作桌面多账号浏览器，也可作为隔离的隐形 Chromium 供 Antigravity、Claude Code、Codex、Cursor、Playwright、browser-use 通过 MCP 与 CDP 驱动。内置 71 工具 MCP 服务器、moltskin-browser CLI、本地 FastAPI 守护进程与 SQLite 存储。提供 macOS/Windows 安装包、Linux 包与源码运行方式，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chromium 159 内核加 10 个 C++ 反检测补丁，附验证脚本 verify_moltskin.py
- 28,927 条一致性硬件签名池，支持 567/1,000 窗口零碰撞导入
- 内置 71 工具零 Runtime.enable MCP 服务器与 moltskin-browser CLI
- 支持从 AdsPower/BitBrowser 及 Excel/CSV/JSON 批量迁移配置

## 适用场景

- 多区域店铺/品牌运营的多账号隔离管理
- 让 Claude Code 等 AI Agent 通过 MCP 驱动隔离浏览器窗口
- 代理机构为客户做环境隔离与本地化 QA
- 给自动化脚本接入带指纹伪装的 Playwright CDP

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### Open-Source Anti-Detect Fingerprint Browser for Multi-Account & AI Agents
> L19: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L129: Drive isolated Moltskin windows from **Google Antigravity**, **Claude Code**, **OpenAI Codex (GPT)**, **Cursor**, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8181cb1c2279` · [字段定义](../../DATASET.md)*
