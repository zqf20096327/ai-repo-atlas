# Peteroooooooo/remote-control

⭐ 1,058 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Peteroooooooo/remote-control) · [官网](https://peteroooooooo.github.io/remote-control/) · 个人维护 · 中文 README

**免账号跨平台远程桌面/终端，支持 AI Agent 操控**

基于 Rust 与 iroh 的开源远程控制工具，覆盖 Windows/macOS/Linux/Android/iOS/HarmonyOS 六端，提供远程桌面（4K 144 fps、4:4:4）、远程终端、文件传输、虚拟屏/隐私屏、手柄支持等功能。连接采用直连优先，支持 EasyTier 组网与自建 rc-relay 中转，QUIC+BBRv3+FEC 抗弱网。AI 部分为主控端一键安装 Skill 接入 Claude Code/Codex，通过 CLI 让 Agent 截屏、找窗口、操控界面与执行命令。安装包发布于 GitHub Releases，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六端互控：桌面三端互控，移动三端主控，免账号使用
- AI Agent 集成：一键装 Skill 接 Claude Code / Codex，CLI 提供截屏/窗口/UI 操控/远程执行命令
- 网络灵活：直连/EasyTier 组网/自建 rc-relay 中转，QUIC+BBRv3+动态 FEC
- 双向文件传输支持断点续传、离线队列与剪贴板同步

## 适用场景

- 出门在外用手机或另一台电脑控制家里/公司的电脑
- 让 Claude Code 等 Agent 远程操作桌面软件和跑命令
- 弱网或跨境环境下远程办公
- 批量装机与远程运维多台设备

## 场景标签

 · 领域:远程访问/桌面工具

## 证据(README 行号)

> L12:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L31: - **AI Agent 与命令行**：一键装 Skill 接 Claude Code / Codex，远程终端、传文件，直接看屏操控桌面软件。
> L139: ### 4. AI Agent 与 CLI

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 83 --> 1146
    line [171, 180, 193, 200, 219, 317, 416, 540, 625, 669, 699, 732, 762, 792, 814, 855, 893, 970, 1022, 1058]
```

2026-12-10 171 → 2026-12-31 1,058（+887）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ca2f01b5794f` · [字段定义](../../DATASET.md)*
