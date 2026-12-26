# Peteroooooooo/remote-control

⭐ 855 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**免账号跨平台远程桌面与终端工具，内置 AI Agent 桌面操控**

基于 Rust 与 iroh 的免账号跨平台远程控制工具：Windows/macOS/Linux 三端互控，Android/iOS/HarmonyOS NEXT 作主控端，提供远程桌面、双向文件传输、远程终端、隐私屏、虚拟屏与虚拟手柄等。网络层默认 P2P 直连（QUIC+BBRv3），不通时可启用内置 EasyTier 组网或自建 rc-relay 中转。AI 部分：通过设置页一键安装 AI Skills，让 Claude Code/Codex 远程看屏操控图形界面或执行命令与传文件。Windows 提供单文件，macOS 原生 App，Linux 有 deb 与无头包，iOS/鸿蒙需自签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全 6 端免账号，扫码/连接码配对，内置 EasyTier 组网与自建 rc-relay 中转
- AI Skills 集成 Claude Code/Codex，可远程看屏点击、打字、切窗口或执行命令
- 远程桌面支持 4K 144fps、4:4:4、虚拟屏（60–240Hz）与隐私屏
- 提供 shot/ui/exec/cp 等 CLI 命令，支持 Windows 批量部署

## 适用场景

- 在外用手机或另一台电脑远程控制家里/公司的电脑
- 让 Claude Code 等 AI Agent 远程操作没有命令行的图形软件
- 直连不通时通过 EasyTier 或自建中转跨网连接设备
- 批量初始化多台 Windows 被控机器并远程运维

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L33: - **原生 AI Agent 与命令行**：一键装好 Skill，让 Claude Code / Codex 直接**像人一样看屏幕操控桌面软件**（Win / macOS），或**远程跑命令、传文件**（三端桌面通用）。
> L126: 主控端打开 **「设置 → AI 集成 → 配置 AI Skills → 安装」**，Claude Code / Codex 就能直接跨电脑干活，主要分两块：

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 103 --> 923
    line [171, 180, 193, 200, 219, 317, 416, 540, 625, 669, 699, 732, 762, 792, 814, 855]
```

2026-12-10 171 → 2026-12-26 855（+684）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1d738484bac3` · [字段定义](../../DATASET.md)*
