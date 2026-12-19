# wbw20000/gold-vm-manager

⭐ 18 · Python · 推送 2026-12-18 · [GitHub](https://github.com/wbw20000/gold-vm-manager) · [官网](https://goldvmmanager.com) · 个人维护 · 中文 README

**给 AI 编码 Agent 提供隔离 Debian/macOS 虚拟机的管理器**

面向 Apple Silicon Mac（及 Windows WHPX）的虚拟机管理器，为 Claude Desktop/Claude Code 等 AI 编码工具创建隔离的 Debian 13 桌面或 macOS 虚拟机。每台虚拟机独立配置代理节点（Clash/Mihomo YAML），受保护启动下客机仅经代理出站、代理断开不直连；支持共享目录（默认只读）、双向剪贴板、磁盘扩容与国内镜像加速。可选付费扩展 Mailbox 实现宿主 AI 总控经单向信箱调度客机内 Agent。macOS/Windows 提供安装包，亦支持源码安装。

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

- 隔离虚拟机内运行 Claude Desktop/Claude Code，受保护启动仅经代理出站
- 每机独立 Clash/Mihomo 代理节点配置，支持国内镜像加速与 GPG/SHA-256 校验
- 项目目录默认只读共享，剪贴板同步可按单机开关
- 可选 Mailbox 扩展支持宿主 AI 总控（Codex CLI、Cursor 等）经信箱调度客机 Agent

## 适用场景

- 在独立隔离环境里运行 Claude Code 做编码任务
- 多台虚拟机并发跑多路 Claude Code
- 让客机流量只经指定代理节点出站
- 为 AI 编码工具准备隔离的 Debian 桌面环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: 在 Apple Silicon Mac 上，为 Claude Desktop 和 Claude Code 准备一台独立的 Debian 桌面。也可以创建完整的 macOS 虚拟机。每台机器独立配置代理和共享目录，项目目录默认只读。
> L64: 免费的开源底座 **Gold VM Manager** 永久完整可用。如果你希望让宿主机上的 AI 总控（Antigravity、Codex CLI、DeepSeekHarness、Claude Code、Orca、Cursor 

## 星数曲线

```mermaid
xychart-beta
    title "wbw20000/gold-vm-manager 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-17 17 → 2026-12-19 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `19c4cfbadc99` · [字段定义](../../DATASET.md)*
