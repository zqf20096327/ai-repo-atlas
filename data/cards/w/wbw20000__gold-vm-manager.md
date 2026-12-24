# wbw20000/gold-vm-manager

⭐ 18 · Python · 推送 2026-12-23 · [GitHub](https://github.com/wbw20000/gold-vm-manager) · [官网](https://goldvmmanager.com) · 个人维护 · 中文 README

**为 AI 编程 agent 提供隔离 Debian/macOS 虚拟机的管理器**

面向 Apple Silicon Mac 与 Windows（WHPX）的虚拟机管理器：为 Claude Code 等 AI 编程 agent 创建隔离的 Debian 13 桌面或 macOS 虚拟机，支持一键预装、国内镜像加速 Debian 下载（自动回退官方源并校验 GPG/SHA-256）、独立代理出口与项目目录默认只读共享。受保护启动下客机仅经配置代理出站。提供 macOS DMG 与 Windows 安装包；可选付费扩展 Mailbox 实现宿主 AI 总控经单向信箱目录调度客机内 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apple Silicon 上为 Claude Code 准备独立 Debian/macOS 虚拟机
- 受保护启动：客机仅经代理节点出站，代理断开不直连
- 国内镜像加速 Debian 下载，失败自动回退并校验 GPG/SHA-256
- 项目目录默认只读共享，v1.7.8 起支持双向剪贴板同步

## 适用场景

- 在隔离虚拟机内运行 Claude Code 做编程任务
- 为 AI 总控（Codex CLI/Cursor 等）配置安全隔离的执行环境
- 需要经代理出口控制 AI 工具网络流量的场景

## 场景标签

 · 领域:开发者工具/虚拟机与隔离

## 证据(README 行号)

> L14: 在 Apple Silicon Mac 上，为 Claude Desktop 和 Claude Code 准备一台独立的 Debian 桌面。也可以创建完整的 macOS 虚拟机。每台机器独立配置代理和共享目录，项目目录默认只读。
> L64: 免费的开源底座 **Gold VM Manager** 永久完整可用。如果你希望让宿主机上的 AI 总控（Antigravity、Codex CLI、DeepSeekHarness、Claude Code、Orca、Cursor 

## 星数曲线

```mermaid
xychart-beta
    title "wbw20000/gold-vm-manager 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-17 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f278bb3417e2` · [字段定义](../../DATASET.md)*
