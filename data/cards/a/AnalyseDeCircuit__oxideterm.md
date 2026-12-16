# AnalyseDeCircuit/oxideterm

⭐ 2,256 · Rust · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/AnalyseDeCircuit/oxideterm) · [官网](https://oxideterm.app) · 组织维护 · 中文 README

**面向服务器运维者的原生 SSH 客户端，集成终端/文件/IDE/AI**

基于 Rust 与 GPUI 的开源原生 SSH 客户端，覆盖 macOS/Windows/Linux。将终端、SFTP 文件管理、远程 IDE、端口转发、远程桌面与主机监控整合进单窗口，支持最多 16 分格。AI 部分为可选项：通过 ACP 接入 Claude Code/Codex 等编码 agent，MCP 使 agent 可读取终端并连接主机，自带 SKILL.md 技能。默认离线可用、无遥测、无需账号，支持 --offline 标志适配隔离网络。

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

- 单窗口整合 SSH/Mosh/SFTP/Docker/Serial/Telnet/BLE/RDP/VNC/SPICE 连接
- MCP 让 agent 读取打开的终端并连接主机，权限可撤销
- GPUI 原生 GPU 绘制，macOS 空闲约 81 MB、Windows 约 24 MB
- 从 ~/.ssh/config 及 SecureCRT/Xshell/Termius 等 8 款客户端导入连接

## 适用场景

- 在一个窗口里完成服务器终端、文件传输与远程代码编辑
- 让 Claude Code 等 agent 通过 ACP/MCP 操作远程主机
- 从其他 SSH 客户端批量迁移已有会话配置
- 在隔离网络中离线使用终端工具

## 场景标签

 · 领域:开发者工具/远程连接

## 证据(README 行号)

> L22: OxideTerm is a free, open-source native SSH client for macOS, Windows and Linux. Working on a server usually means 
> L31: - **Offline-ready, AI optional.** One switch, or the `--offline` flag, turns off update checks, version history and
> L32: - **Built for coding agents.** Claude Code and Codex connect over ACP, other agent CLIs launch in one click, and MC

## 星数曲线

```mermaid
xychart-beta
    title "AnalyseDeCircuit/oxideterm 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1837 --> 2294
    line [1875, 1886, 1893, 1910, 1949, 1964, 1971, 1992, 2021, 2036, 2057, 2066, 2074, 2083, 2102, 2110, 2126, 2133, 2145, 2154, 2185, 2200, 2212, 2222, 2231, 2256]
```

2026-11-17 1,875 → 2026-12-16 2,256（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `50ae31a7a16c` · [字段定义](../../DATASET.md)*
