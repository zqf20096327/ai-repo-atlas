# AnalyseDeCircuit/oxideterm

⭐ 2,212 · Rust · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/AnalyseDeCircuit/oxideterm) · [官网](https://oxideterm.app) · 组织维护 · 中文 README

**给开发者的一体化原生 SSH 客户端，含 AI/MCP 能力**

面向远程服务器运维与开发的免费原生 SSH 客户端，覆盖 macOS、Windows 和 Linux。将终端、SFTP 文件管理、远程 IDE、端口转发、Docker、串口/Telnet/BLE、RDP/VNC/SPICE 远程桌面整合在单窗口，最多 16 分屏。采用 Rust + GPUI 原生 GPU 渲染，无 Electron/WebView/遥测。AI 部分默认关闭、按需开启，通过 MCP 让 agent 读取终端并连接主机，支持 Claude Code/Codex 经 ACP 接入，自带 SKILL.md 技能与远程 IDE。连接数据可自托管加密同步，支持 --offline 离线模式适配隔离网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 SSH、Mosh、ET、SFTP、Docker、Serial、Telnet、BLE、RDP/VNC/SPICE 等多种连接方式
- MCP 集成：agent 可读取打开的终端、连接主机，权限可撤销；Claude Code/Codex 经 ACP 接入
- GPUI 原生 GPU 渲染，README 称 macOS 空闲内存约 81 MB、Windows 约 24 MB
- 支持从 ~/.ssh/config 及 8 种主流客户端导入会话，加密自托管云同步

## 适用场景

- 一站式管理服务器终端、文件、端口转发与远程桌面
- 让 AI agent 通过 MCP 读取终端并操作远程主机
- 从其他 SSH 客户端批量迁移已有会话配置
- 隔离网络环境下的离线服务器运维

## 场景标签

 · 领域:开发者工具/终端与远程连接

## 证据(README 行号)

> L23: OxideTerm is a free, open-source native SSH client for macOS, Windows and Linux. Working on a server usually means 
> L32: - **Offline-ready, AI optional.** One switch, or the `--offline` flag, turns off update checks, version history and
> L33: - **Built for coding agents.** Claude Code and Codex connect over ACP, other agent CLIs launch in one click, and MC

## 星数曲线

```mermaid
xychart-beta
    title "AnalyseDeCircuit/oxideterm 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1825 --> 2234
    line [1859, 1865, 1871, 1875, 1886, 1893, 1910, 1949, 1964, 1971, 1992, 2021, 2036, 2057, 2066, 2074, 2083, 2102, 2110, 2126, 2133, 2145, 2154, 2185, 2200]
```

2026-11-13 1,859 → 2026-12-12 2,200（+341）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3315b087c27d` · [字段定义](../../DATASET.md)*
