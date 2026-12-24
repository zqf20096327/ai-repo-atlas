# yushui2022/Moltskin-Browser

⭐ 309 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**面向多账号与 AI Agent 的开源反检测指纹浏览器**

基于 10 个 C++ 补丁修改的 Chromium 159 内核构建的反检测浏览器：每个配置文件拥有独立硬件/Canvas/WebGL/WebRTC 指纹、独立 Cookie 与专属代理，内置 11,474 条一致性硬件指纹池与 300+ 系统字体模拟。既可作为桌面多账号浏览器使用，也可通过内置 64 工具 MCP Server、moltskin-browser CLI 或 3 行 CDP 代码接入 Claude Code、Codex、Cursor、Playwright、browser-use 等 Agent 与自动化工具。提供 macOS/Windows/Linux 安装包，数据本地存储（SQLite + OS Keychain/DPAPI），MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个 C++ 补丁的 Chromium 159 内核，通过 BrowserScan/CreepJS/Sannysoft 等检测
- 11,474 条跨 macOS/Windows 一致性硬件指纹池，批量创建零碰撞
- 内置 64 工具零 Runtime.enable 的 MCP Server 与 moltskin-browser CLI
- 多模态 Side Agent（图像对话 + screenshot_page 视觉）与 fast/human 双模式控制

## 适用场景

- 多区域店铺/品牌运营与代理商客户账号隔离
- 让 Claude Code、Codex 等 Agent 驱动隔离浏览器窗口执行任务
- 本地化 QA 与隐私隔离浏览
- 从 AdsPower/BitBrowser 等表格批量迁移配置文件

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: **Moltskin** is an open-source **anti-detect fingerprint browser** built on 10 orthogonal C++ patches for Chromium 
> L129: Drive isolated Moltskin windows from **Google Antigravity**, **Claude Code**, **OpenAI Codex (GPT)**, **Cursor**, 

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 337
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79, 86, 100, 226, 244, 260, 270, 309]
```

2026-12-04 20 → 2026-12-24 309（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b8a494ca2ff7` · [字段定义](../../DATASET.md)*
