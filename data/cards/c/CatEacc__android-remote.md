# CatEacc/android-remote

⭐ 21 · HTML · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/CatEacc/android-remote) · [官网](https://cateacc.github.io) · 个人维护 · 中文 README

**全平台远控工具，附带 18 个 AI MCP 真机/桌面操控工具**

零第三方依赖的跨平台远控工具：支持 Win/macOS/Ubuntu/Debian 电脑互控（DXGI 硬编、WebCodecs 防堆帧画布、剪贴板与文件同步）、手机控电脑、电脑 60 FPS H.264 控安卓真机（音频转发、息屏防窥、ADB mDNS 重连）。提供 Windows 免安装 EXE 与 369 KB Android APK，公网接入支持自带 Cloudflare 域名与 Tailscale/ZeroTier P2P。内置 MCP 服务端（Streamable HTTP 与 Stdio），暴露 18 个截屏/点击/输入等工具供 AI 客户端调用。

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

- 电脑互控与电脑控安卓，60 FPS H.264 硬编与音频转发
- 内置 MCP 服务端，提供 18 个桌面与真机原子操控工具
- 零 npm 第三方依赖，配置与密钥仅存本机 ar-config.json
- 支持自带 Cloudflare 永久域名与 Tailscale/ZeroTier P2P 直连

## 适用场景

- 手机或电脑远程控制另一台电脑办公
- 在电脑上以 60 FPS 操控 Android 真机调试
- 让 Claude Code、Cursor 等 MCP 客户端用自然语言操控手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  零依赖开源全平台 60 FPS 远控与 Computer-Use + Phone-Use AI MCP 平台
> L38: |**Computer-Use + Phone-Use 双栈 AI MCP**|内置标准 Streamable HTTP (`POST /mcp`) 与 Stdio MCP 服务端，提供 **18 个原子操控工具**（10 个 A
> L91: `AR远控` 启动后会自动在本地暴露标准 **Model Context Protocol (MCP)** 接口，可直接接入 **Antigravity、Claude Code、Cursor、Windsurf、Cline** 等任

## 星数曲线

```mermaid
xychart-beta
    title "CatEacc/android-remote 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4 --> 24
    line [5, 17, 18, 19, 20, 23, 22, 21, 21]
```

2026-12-07 5 → 2026-12-28 21（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a9c71f5fbbef` · [字段定义](../../DATASET.md)*
