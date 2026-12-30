# Peteroooooooo/remote-control

⭐ 1,022 · Rust · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**免账号跨平台远程桌面与终端控制工具，内置 AI Agent 集成**

基于 Rust 与 iroh 的远程控制工具，覆盖 Windows/macOS/Linux 桌面互控、Android/iOS/HarmonyOS NEXT 作主控，支持 4K 144fps 视频流、双向文件传输、虚拟屏、隐私屏、Xbox 手柄直通与虚拟键鼠。连接采用 QUIC+BBRv3 端到端加密，直连不通时可启用内置 EasyTier 组网或自建 rc-relay 中转。免注册、扫码配对，Windows 单文件即用。内置 CLI 支持 AI Skill 一键安装，使 Claude Code/Codex 可远程截屏、操控界面、跑命令与传文件。大版本迭代不保证向后兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Windows/macOS/Linux 三端互控，移动端作主控，免账号扫码配对
- 内置 EasyTier 组网与自建 rc-relay 中转，QUIC+BBRv3 加密
- 一键安装 AI Skill，Claude Code/Codex 可远程看屏操控桌面
- 原生 CLI 覆盖截屏、窗口查找、界面操控、终端与文件传输

## 适用场景

- 异地控制家里或公司的 Windows/macOS/Linux 电脑
- 用手机或平板当触控板和手柄操控电脑
- 通过 Claude Code 让 AI 跨电脑执行命令和操作软件
- 自建中转实现复杂网络环境下的远程连接

## 场景标签

 · 领域:远程桌面/远程访问工具

## 证据(README 行号)

> L12:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L32: - **原生 AI Agent 与命令行**：一键安装 Skill，让 Claude Code / Codex 直接**看屏幕操控桌面软件**（Win / macOS）或**远程跑命令、传文件**（三端通用）。

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 86 --> 1107
    line [171, 180, 193, 200, 219, 317, 416, 540, 625, 669, 699, 732, 762, 792, 814, 855, 893, 970, 1022]
```

2026-12-10 171 → 2026-12-30 1,022（+851）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f7618012dea6` · [字段定义](../../DATASET.md)*
