# AnalyseDeCircuit/oxideterm

⭐ 2,337 · Rust · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/AnalyseDeCircuit/oxideterm) · [官网](https://oxideterm.app) · 组织维护 · 中文 README

**面向服务器运维者的原生 SSH 客户端，集成终端/文件/IDE/AI 助手**

基于 GPUI 的原生 SSH 客户端，覆盖 macOS、Windows 与 Linux，将终端、SFTP 文件管理、远程 IDE、端口转发、RDP 远程桌面与主机监控整合到单一窗口。连接层支持 SSH 密钥/证书/Kerberos、跳板链、Mosh、Telnet、串口与 BLE 等多种协议，可从 ~/.ssh/config 及多款第三方客户端导入会话。AI 部分默认关闭，开启后支持 BYOK 接入模型，Claude Code/Codex 经 ACP 接入，MCP 使 agent 可读取终端与连接主机，权限可撤销。空闲内存约 24–81 MB，支持 --offline 离线模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单窗口整合终端、SFTP、远程 IDE、端口转发与 RDP，最多 16 分屏
- 经 ACP 接入 Claude Code/Codex，MCP 让 agent 读取终端与连接主机
- GPUI 原生 GPU 渲染，无 Electron/WebView，空闲内存 24–81 MB
- --offline 开关关闭联网请求，适配隔离网络，AI 默认关闭

## 适用场景

- 用一个客户端替代 PuTTY/WinSCP/VS Code 管理多台服务器
- 在隔离内网环境中使用无遥测的本地终端工具
- 让 coding agent 通过 MCP 读取终端输出并连接主机
- 低内存设备上同时开多个 SSH 会话与文件传输

## 场景标签

 · 领域:开发工具/远程运维

## 证据(README 行号)

> L22: OxideTerm is a free, open-source native SSH client for macOS, Windows and Linux. Working on a server usually means 
> L31: - **Offline-ready, AI optional.** One switch, or the `--offline` flag, turns off update checks, version history and
> L32: - **Built for coding agents.** Claude Code and Codex connect over ACP, other agent CLIs launch in one click, and MC

## 星数曲线

```mermaid
xychart-beta
    title "AnalyseDeCircuit/oxideterm 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1849 --> 2381
    line [1893, 1910, 1949, 1964, 1971, 1992, 2021, 2036, 2057, 2066, 2074, 2083, 2102, 2110, 2126, 2133, 2145, 2154, 2185, 2200, 2212, 2222, 2231, 2256, 2277, 2337]
```

2026-11-19 1,893 → 2026-12-18 2,337（+444）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `38db66e58e28` · [字段定义](../../DATASET.md)*
