# AnalyseDeCircuit/oxideterm

⭐ 2,145 · Rust · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/AnalyseDeCircuit/oxideterm) · [官网](https://oxideterm.app) · 组织维护 · 中文 README

**面向服务器运维的一站式原生 SSH 客户端，含可选 AI 助手**

跨 macOS/Windows/Linux 的开源（GPL-3.0）SSH 客户端，为每台服务器提供单一窗口工作区：终端、SFTP 文件管理、端口转发、内置 IDE、主机监控，以及可选的 OxideSens AI 助手（自带 API key 接入，支持 MCP，无平台积分）。技术栈为 Rust + GPUI，宣称无 WebView、无遥测；内存数据来自其 1.x（Tauri）到 2.0（原生）迁移的对比。连接能力覆盖 Mosh、ET、Telnet、串口、BLE、RDP/VNC，部分功能以插件形式从市场安装。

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

- SSH/Mosh/ET/Telnet/串口/BLE/RDP/VNC 多协议连接
- OxideSens 助手使用用户自选的 provider 与 API key，支持 MCP
- 终端、SFTP、端口转发与编辑器共享一条 SSH 连接
- 纯 Rust SSH 栈（russh + aws-lc-rs），GPUI 界面

## 适用场景

- 用一个窗口管理多台服务器的终端、文件与端口转发
- 在网络不稳的环境下通过 Mosh/ET 保持会话
- 远程编辑服务器上的项目文件并查看主机监控
- 通过自带 API key 在运维流程中调用 AI 助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L29: OxideTerm is an SSH client for macOS, Windows and Linux. Each server you connect to gets its own workspace in one w
> L36: - **Bring your own AI.** The OxideSens assistant runs on the provider and API key you choose. There are no OxideTer
> L7: SSH · Mosh · Eternal Terminal · SFTP · Docker · Serial · Telnet · BLE · RDP/VNC/SPICE · SSH tunnels · built-in IDE ·

## 星数曲线

```mermaid
xychart-beta
    title "AnalyseDeCircuit/oxideterm 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1760 --> 2180
    line [1795, 1825, 1832, 1839, 1859, 1865, 1871, 1875, 1886, 1893, 1910, 1949, 1964, 1971, 1992, 2021, 2036, 2057, 2066, 2074, 2083, 2102, 2110, 2126, 2133, 2145, 2145]
```

2026-11-08 1,795 → 2026-12-08 2,145（+350）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `242cb1c30df0` · [字段定义](../../DATASET.md)*
