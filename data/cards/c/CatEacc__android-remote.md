# CatEacc/android-remote

⭐ 23 · HTML · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/CatEacc/android-remote) · [官网](https://cateacc.github.io) · 个人维护 · 中文 README

**给个人用户的开源全平台 60 FPS 远控与安卓 AI 操控 MCP 平台**

零第三方依赖的开源远控工具：Windows 提供免安装 EXE，Android 提供双主题 APK；支持 Win 控 Win/macOS/Ubuntu/Debian（物理键鼠直通、剪贴板同步、文件互传）、手机控电脑与电脑控安卓（H.264 硬编 60 FPS、音频转发）。启动后在本地暴露标准 MCP 接口（Streamable HTTP 与 Stdio），提供截图、UI 控件树、点击、滑动、启动应用、Logcat 等 10 个工具，可接入 MCP 客户端让 AI 操控真机。零中心服务器，域名 Token 仅存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 电脑↔电脑/手机↔电脑/电脑↔安卓三向远控，60 FPS H.264 硬件编码
- 内置 MCP 服务端（Streamable HTTP 与 Stdio），10 个安卓原子操控工具
- 支持自绑 Cloudflare 域名、Tailscale/ZeroTier P2P，零第三方中心服务器
- Windows EXE 免安装解压即用，Android APK 369 KB 零第三方 SDK

## 适用场景

- 手机或电脑远程操控另一台电脑办公
- 在电脑上远程调试和查看安卓真机画面
- 让 Claude Code、Cursor 等 MCP 客户端用自然语言自动操作手机
- 内网穿透/固定地址下自托管远控链路

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L31: |**电脑 <-> 电脑全平台互控（Win / macOS / Ubuntu / Debian）**|支持 **Win 控 Win / macOS / Ubuntu / Debian** 以及任意浏览器直连：内置 **远程电脑地址
> L36: |**AI Phone-Use MCP 服务器**|内置标准 Streamable HTTP (`POST /mcp`) 与 Stdio MCP 服务端，提供 10 个原子操控工具（截图、UI 控件树、点击、滑动、输入、启动应用、

## 星数曲线

```mermaid
xychart-beta
    title "CatEacc/android-remote 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 4 --> 24
    line [5, 17, 18, 19, 20, 23, 23]
```

2026-12-07 5 → 2026-12-20 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `19bb7846adac` · [字段定义](../../DATASET.md)*
