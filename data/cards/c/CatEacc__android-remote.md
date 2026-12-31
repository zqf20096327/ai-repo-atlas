# CatEacc/android-remote

⭐ 21 · HTML · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/CatEacc/android-remote) · [官网](https://cateacc.github.io) · 个人维护 · 中文 README

**给个人用户的零依赖 60FPS 安卓/电脑远控与 Phone-Use MCP 平台**

零 npm 第三方依赖的远控工具，提供电脑互控（Win/macOS/Ubuntu/Debian）、手机控电脑与电脑控 Android 真机三条路径，画面流走 H.264 硬编（DXGI/NVENC/QSV/AMF/VideoToolbox），公网经自带 Cloudflare 域名或 Tailscale/ZeroTier P2P，无中心服务器。内置 MCP 服务端（Streamable HTTP 与 Stdio），暴露 18 个截屏、点击、输入、窗口切换等原子工具，可接入 MCP 客户端让 AI 操控真机。Windows 提供 EXE、Android 提供 APK，macOS/Linux 脚本源码运行。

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

- 内置 MCP 服务端，18 个 Android 真机与桌面原子操控工具
- 60 FPS 硬件 H.264 远控（2M/4M/12M 三档码率）与 48kHz 音频转发
- 零第三方中心服务器：Cloudflare 自有域名 / Tailscale / ZeroTier 自托管连接
- Windows 135KB 原生 EXE 与 369KB 零第三方 SDK 的 Android APK

## 适用场景

- 用 AI 客户端通过自然语言操控 Android 真机做自动化测试
- 手机或电脑远程办公操控另一台电脑
- 局域网/公网远程查看和操作 Android 设备画面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  零依赖开源全平台 60 FPS 远控与 Computer-Use + Phone-Use AI MCP 平台
> L38: |**Computer-Use + Phone-Use 双栈 AI MCP**|内置标准 Streamable HTTP (`POST /mcp`) 与 Stdio MCP 服务端，提供 **18 个原子操控工具**（10 个 A

## 星数曲线

```mermaid
xychart-beta
    title "CatEacc/android-remote 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 4 --> 24
    line [5, 17, 18, 19, 20, 23, 22, 21, 21]
```

2026-12-07 5 → 2026-12-31 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1254db4125a0` · [字段定义](../../DATASET.md)*
