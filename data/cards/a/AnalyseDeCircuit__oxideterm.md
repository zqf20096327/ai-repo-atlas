# AnalyseDeCircuit/oxideterm

⭐ 2,110 · Rust · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/AnalyseDeCircuit/oxideterm) · [官网](https://oxideterm.app) · 个人维护 · 中文 README

**开源原生 SSH 客户端：多服务器统一工作区，带可选 AI 助手**

面向 macOS、Windows 和 Linux 的 SSH 客户端，每个服务器连接对应一个工作区，集成本地与远程终端、SFTP 文件管理器、端口转发、远程代码编辑器、主机监控与远程桌面（RDP/VNC）。基于 Rust 与 GPUI 绘制界面，SSH 栈使用 russh，不依赖 OpenSSL。支持从 ~/.ssh/config 及多款客户端导入连接。内置 OxideSens AI 助手，使用用户自选的模型提供商与 API key。GPL-3.0 开源，无账号与遥测。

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

- 一个窗口内按服务器组织终端、SFTP、编辑器与端口转发，共享单条 SSH 连接
- GPUI 原生绘制界面（Rust 实现，无 WebView/Electron），SSH 栈基于 russh
- 支持 SSH/Mosh/Telnet/Serial/RDP/VNC/SFTP 多协议，可导入 SecureCRT、Xshell、Termius 等客户端连接
- OxideSens AI 助手使用用户自选提供商与 API key，无内置积分

## 适用场景

- 在统一工作区中管理多台服务器的终端、文件与端口转发
- 断网后恢复会话继续远程编辑（vim/htop）
- 远程开发：浏览、编辑服务器上的项目并监控主机状态
- 从其他 SSH 客户端批量导入既有会话配置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L29: OxideTerm is an SSH client for macOS, Windows and Linux. Each server you connect to gets its own workspace in one w
> L36: - **Bring your own AI.** The OxideSens assistant runs on the provider and API key you choose. There are no OxideTer

## 星数曲线

```mermaid
xychart-beta
    title "AnalyseDeCircuit/oxideterm 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1692 --> 2148
    line [1753, 1754, 1730, 1795, 1825, 1832, 1839, 1859, 1865, 1871, 1875, 1886, 1893, 1910, 1949, 1964, 1971, 1992, 2021, 2036, 2057, 2066, 2074, 2083, 2102, 2110]
```

2026-11-01 1,753 → 2026-12-04 2,110（+357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c2220f7c27c4` · [字段定义](../../DATASET.md)*
