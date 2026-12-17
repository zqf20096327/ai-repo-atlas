# yushui2022/Moltskin-Browser

⭐ 79 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yushui2022/Moltskin-Browser) · [官网](https://github.com/yushui2022/Moltskin-Browser/releases) · 个人维护 · 中文 README

**面向社媒运营者的本地反指纹浏览器与多窗口 AI 自动化工作台**

基于定制补丁 Chromium 158（42 个可审计 C++ 补丁）构建的开源反检测浏览器与多窗口 AI 自动化工作室。提供 30 个内置平台的多账号管理、本地 Fernet 加密凭据库与 RFC 6238 2FA 码、住宅代理池解析与本地回环 ProxyBridge、60fps 内嵌多窗口实时视口墙。AI 部分：自然语言并行编排多窗口、三种治理模式（审批/自动/单飞）、每窗口隔离的记忆存储，并内置面向 Claude、ChatGPT、Gemini、Grok、Perplexity、DeepSeek 的加固专用窗口。数据（SQLite WAL）100% 本地存储。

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

- 42 个可审计 C++ 补丁的定制 Chromium 引擎，数据 100% 本地（SQLite WAL + Fernet 加密）
- 自然语言并行编排多隔离窗口，Approval/Auto/Solo 三种治理模式
- 30 个内置平台多账号管理 + 本地密码库与实时 TOTP 2FA 码
- MCP 服务器（57+ 工具）可对接 Claude Code、OpenAI Codex、Cursor 等客户端

## 适用场景

- 社媒多账号的隔离环境登录与日常运营
- 跨境电商店铺的一店一 IP 隔离与预检
- 多窗口轮转采集与线索提取（邮件/电话）
- 通过自然语言让 AI 同时操作多个浏览器窗口

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L39: **Moltskin** is a local-first, open-source anti-detect browser and multi-window AI automation studio built on a cus
> L63: |Bind **Social, E-Commerce, AI & Email** (`Gmail`, `Outlook`, `Proton`, `Yahoo`, `Work Mail`) on a single profile w
> L125: Connect **Claude Code**, **OpenAI Codex**, **Cursor**, **Claude Desktop**, or **Antigravity** directly to your loc

## 星数曲线

```mermaid
xychart-beta
    title "yushui2022/Moltskin-Browser 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 15 --> 84
    line [20, 21, 22, 23, 24, 37, 50, 62, 64, 77, 79]
```

2026-12-04 20 → 2026-12-17 79（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `7f60eab80da3` · [字段定义](../../DATASET.md)*
