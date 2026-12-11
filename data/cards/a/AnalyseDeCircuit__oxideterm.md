# AnalyseDeCircuit/oxideterm

⭐ 2,185 · Rust · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/AnalyseDeCircuit/oxideterm) · [官网](https://oxideterm.app) · 个人维护 · 中文 README

**给远程服务器运维者的原生化一体化 SSH 客户端，集成 AI 与 IDE**

面向需要在多台服务器间切换终端、文件传输、配置编辑与负载监控的用户，将 SSH/Mosh/SFTP/端口转发/远程 IDE/远程桌面整合进单一原生窗口。使用 Rust 与 GPUI 直接在 GPU 上绘制，无 Electron/WebView，README 给出 1.x（Tauri）到 2.0 的空闲内存对比数据。AI 部分：通过 ACP 接入 Claude Code 与 Codex，一键启动 agent CLI，MCP 让 agent 读取终端与连接主机，带权限撤销机制，并提供 SKILL.md 技能。插件市场提供 Mosh、ET、RDP/VNC 等扩展能力，支持自托管加密云同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 接入 Claude Code/Codex，MCP 让 agent 读取终端与连接主机（权限可撤销）
- Rust + GPUI 原生绘制，README 记载 macOS 空闲 81 MB / Windows 24 MB
- 支持 SSH/Mosh/ET/SFTP/Docker/Serial/Telnet/BLE 及 RDP/VNC/SPICE，跨 x64/ARM64/RISC-V/LoongArch64
- 从 ~/.ssh/config 及 SecureCRT/Xshell/Termius 等 8 款客户端导入会话

## 适用场景

- 用一个窗口完成服务器终端、文件传输、端口转发与远程编辑
- 让 Claude Code 等 coding agent 通过 MCP 操作终端与连接主机
- 从其他 SSH 客户端批量迁移已有会话配置
- 在低配置机器上运行占用更少的远程连接工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L23: OxideTerm is a free, open-source native SSH client for macOS, Windows and Linux. Working on a server usually means 
> L32: - **Built for coding agents.** Claude Code and Codex connect over ACP, other agent CLIs launch in one click, and MC

## 星数曲线

```mermaid
xychart-beta
    title "AnalyseDeCircuit/oxideterm 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1805 --> 2219
    line [1839, 1859, 1865, 1871, 1875, 1886, 1893, 1910, 1949, 1964, 1971, 1992, 2021, 2036, 2057, 2066, 2074, 2083, 2102, 2110, 2126, 2133, 2145, 2154, 2185, 2185]
```

2026-11-12 1,839 → 2026-12-11 2,185（+346）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1d64f9efb7de` · [字段定义](../../DATASET.md)*
