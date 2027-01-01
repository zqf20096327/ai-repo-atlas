# PaddyDu/WinInMac

⭐ 14 · Swift · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/PaddyDu/WinInMac) · 个人维护 · 中文 README

**给 Mac 用户的原生 Windows RDP/RemoteApp 客户端，带 AI Agent CLI**

面向 Apple Silicon Mac 的原生 Windows 远程桌面客户端，基于 SwiftUI + Metal + FreeRDP 3 构建：将远程 Windows 应用以无边框原生窗口呈现（Coherence 风格 RemoteApp，MS-RDPERP），支持 120Hz Metal 渲染、Dock 常驻与图标提取、⌘/⌥ 快捷键映射、触控板手势、音频/剪贴板/文件夹共享与 Finder 拖放。内置 wininmac CLI 与本地 IPC，供 Claude Code/Codex/Cursor 等编程 Agent 通过命令行检查和操作远程 Windows 主机，默认含仅密钥 SSH、破坏性命令拦截与审计日志等安全机制。仅支持 Apple Silicon、macOS 14.0+，不支持 RD Gateway 与 Azure Virtual Desktop 等企业场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Coherence 风格 RemoteApp：单个 Windows 应用以原生 NSWindow 呈现并自动生成 Dock 代理
- 120Hz Metal 渲染、动态分辨率适配（MS-RDPEDISP）与原生光标同步
- 内置 wininmac CLI + 本地 IPC，供 AI Agent 无侵入操作远程 Windows 主机
- 默认安全机制：公钥专用 SSH、破坏性命令拦截、脱敏审计日志、零遥测

## 适用场景

- 把远程 Windows 服务器或云主机当作原生 Mac 应用窗口使用
- 让 Claude Code/Cursor 等 Agent 通过 CLI 检查并操作远程 Windows 环境
- 在低开销（无本地 VM）前提下以 Mac 输入习惯操作 Windows 应用

## 场景标签

 · 领域:远程桌面/桌面工具

## 证据(README 行号)

> L5: **Native macOS Windows Desktop, Coherence-Style RemoteApp & AI-Ready CLI Client for Apple Silicon**
> L44: ## AI Agent Ready (`wininmac` CLI + Local IPC)
> L109: WinInMac is built specifically for **Apple Silicon Macs connecting directly over LAN or VPN to Windows 10/11 Pro a

## 星数曲线

```mermaid
xychart-beta
    title "PaddyDu/WinInMac 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-30 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `488061b7c66f` · [字段定义](../../DATASET.md)*
