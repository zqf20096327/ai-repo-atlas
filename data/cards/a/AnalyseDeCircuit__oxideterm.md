# AnalyseDeCircuit/oxideterm

⭐ 2,133 · Rust · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/AnalyseDeCircuit/oxideterm) · [官网](https://oxideterm.app) · 组织维护 · 中文 README

**给运维与开发者的多协议远程工作台 SSH 客户端**

OxideTerm 是面向 macOS/Windows/Linux 的开源 SSH 客户端，以单窗口工作区组织服务器连接：每台主机聚合终端、SFTP 文件管理、端口转发、远程 IDE、主机监控与 Docker 管理等页面，支持最多 16 窗格混排。连接层覆盖 Mosh、Telnet、串口、BLE、RDP/VNC（部分为插件）与多种跳板/代理方式。使用 Rust + GPUI 原生渲染，不依赖 WebView。AI 部分为可选的 OxideSens 助手，使用用户自选的提供商与 API key，无内置计费。GPL-3.0 许可。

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

- 每台服务器一个工作区：终端/SFTP/转发/IDE 共享一条 SSH 连接
- 断线宽限期恢复，保留 vim/htop 等全屏程序现场
- Rust + GPUI 原生渲染，空闲内存 81 MB（macOS）/24 MB（Windows）
- OxideSens AI 助手支持自带提供商与 API key

## 适用场景

- 集中管理多台服务器的终端、文件与端口转发
- 在远程项目上直接使用内置 IDE 编辑代码
- 通过插件在窗口内打开 RDP/VNC 远程桌面
- 用自带 API key 的 AI 助手辅助服务器操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L29: OxideTerm is an SSH client for macOS, Windows and Linux. Each server you connect to gets its own workspace in one w
> L36: - **Bring your own AI.** The OxideSens assistant runs on the provider and API key you choose. There are no OxideTer

## 星数曲线

```mermaid
xychart-beta
    title "AnalyseDeCircuit/oxideterm 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1690 --> 2173
    line [1730, 1795, 1825, 1832, 1839, 1859, 1865, 1871, 1875, 1886, 1893, 1910, 1949, 1964, 1971, 1992, 2021, 2036, 2057, 2066, 2074, 2083, 2102, 2110, 2126, 2133]
```

2026-11-06 1,730 → 2026-12-06 2,133（+403）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `9dc190a6096a` · [字段定义](../../DATASET.md)*
