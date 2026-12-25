# wbw20000/gold-vm-manager

⭐ 18 · Python · 推送 2026-12-24 · [GitHub](https://github.com/wbw20000/gold-vm-manager) · [官网](https://goldvmmanager.com) · 个人维护 · 中文 README

**为 Claude Code 等 AI 编程代理提供隔离 Debian/macOS 虚拟机的管理器**

在 Apple Silicon Mac 与 Windows（WHPX）上创建并管理隔离的 Debian/macOS 虚拟机，供 Claude Code、Claude Desktop 等 AI 编程代理在其中运行；每台机器独立配置代理出口（Clash/Mihomo YAML、受保护启动仅经代理出站）、共享目录默认只读，支持国内镜像加速 Debian 下载、剪贴板同步、TigerVNC 桌面访问、磁盘扩容与删除重建。核心底座开源免费；可选 Mailbox 扩展为宿主 AI 总控提供单向信箱调度，需付费买断。macOS/Windows 均提供安装包，亦可从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 隔离虚拟机内运行 Claude Code/Desktop，支持 Mac 与 Windows (WHPX)
- 受保护启动仅允许客机经配置的代理节点出站，代理断开不自动直连
- 共享项目目录默认只读，并支持单向信箱扩展调度客机内代理
- Debian 下载支持中科大/清华等国内镜像，校验 GPG/SHA-256

## 适用场景

- 在隔离虚拟机里运行 Claude Code 做编程任务
- 为 AI 代理配置独立代理出口，隔离宿主环境
- 并发运行多路 Claude Code 实例

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: 在 Apple Silicon Mac 上，为 Claude Desktop 和 Claude Code 准备一台独立的 Debian 桌面。也可以创建完整的 macOS 虚拟机。每台机器独立配置代理和共享目录，项目目录默认只读。
> L64: 免费的开源底座 **Gold VM Manager** 永久完整可用。如果你希望让宿主机上的 AI 总控（Antigravity、Codex CLI、DeepSeekHarness、Claude Code、Orca、Cursor 

## 星数曲线

```mermaid
xychart-beta
    title "wbw20000/gold-vm-manager 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-25"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-17 17 → 2026-12-25 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `956ae0a58304` · [字段定义](../../DATASET.md)*
