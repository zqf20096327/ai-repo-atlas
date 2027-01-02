# Peteroooooooo/remote-control

⭐ 1,110 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Peteroooooooo/remote-control) · [官网](https://peteroooooooo.github.io/remote-control/) · 个人维护 · 中文 README

**免账号跨平台远程桌面，支持终端与 AI Agent 操控**

基于 Rust 与 iroh 的开源远程桌面工具，覆盖 Windows/macOS/Linux/Android/iOS/HarmonyOS 六端，免账号使用。提供 4K 144 fps 桌面互控、双向文件传输、虚拟屏/隐私屏、Xbox 手柄与虚拟键鼠；连接方式含局域网直连、EasyTier 组网与自建 rc-relay 中转（QUIC + BBRv3 + 动态 FEC）。AI 部分为主控端一键安装 Skill 后让 Claude Code / Codex 通过 CLI 截屏、操控窗口与远程执行命令。桌面端以二进制安装包分发，AGPL-3.0 许可。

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

- 六端互控：Win/macOS/Linux 互控，移动三端可主控
- AI Agent 集成：一键装 Skill 接 Claude Code / Codex，远程截屏、找窗口、跑命令
- 三种连接路径：直连、EasyTier 组网、自建 rc-relay 中转
- CLI 覆盖远程终端、文件传输、UI 操控与批量部署

## 适用场景

- 手机/平板远程控制家里的电脑
- 让 Claude Code 或 Codex 通过远程桌面操控另一台机器
- 复杂网络环境下自建中转实现跨网连接
- 批量初始化与运维多台 Windows/macOS/Linux 机器

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L31: - **AI Agent 与命令行**：一键装 Skill 接 Claude Code / Codex，远程终端、传文件，直接看屏操控桌面软件。
> L141: 主控端 **「设置 → AI 集成 → 配置 AI Skills → 安装」**，即可让 Claude Code / Codex 控桌面或跑命令：

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 80 --> 1175
    line [171, 180, 193, 200, 219, 317, 416, 540, 625, 669, 699, 732, 762, 792, 814, 855, 893, 970, 1022, 1058, 1084, 1084]
```

2026-12-10 171 → 2027-01-02 1,084（+913）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `230504181318` · [字段定义](../../DATASET.md)*
