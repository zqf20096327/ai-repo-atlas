# Peteroooooooo/remote-control

⭐ 540 · Rust · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**免账号跨平台远程桌面与终端工具，可接入 AI Agent**

基于 Rust 与 iroh 的开源远程控制工具，覆盖 Windows/macOS/Linux 桌面互控与 Android/iOS 主控，提供远程桌面、远程终端、文件传输、隐私屏、虚拟屏与手柄支持。连接基于 QUIC 直连与 NAT 打洞，直连不通时可经 docker 部署的 rc-relay 自建中转。免账号使用，Windows 提供单文件 exe，Linux 提供 deb/tar.gz 包。AI 部分通过设置页一键安装 Skill，使 Claude Code/Codex 能跨设备执行 shell、传文件、截屏与界面操作，调用记录写入本地审计日志。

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

- 免账号、端到端加密，QUIC 直连并支持自建 rc-relay 中转
- 远程桌面支持 4K/144 fps/4:4:4 与双向文件传输
- AI Agent 集成：一键装 Skill 供 Claude Code/Codex 跨设备执行命令、截屏与界面自动化
- CLI 提供 shell/exec/cp/shot/ui 等远程运维命令与批量部署

## 适用场景

- 远程控制家里或公司的 Windows/macOS/Linux 电脑
- 用手机或平板当触控板/导播台操作电脑
- 通过 Claude Code 跨多台电脑跑命令、排查故障
- 公司或校园网受限环境自建中转完成远程连接

## 场景标签

 · 领域:远程访问/系统工具

## 证据(README 行号)

> L8:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L28: - **原生 AI Agent 与命令行**：一键装 Skill，让 Claude Code、Codex 直接跨电脑跑命令、传文件、截屏并操作桌面软件。
> L107: 主控端打开 **「设置 → AI 集成 → 配置 AI Skills → 安装」**，Claude Code / Codex 就能直接跨设备写代码、排查故障或操作桌面软件（「我的设备」免确认）。Windows、macOS 与 L

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 135 --> 576
    line [171, 180, 193, 200, 219, 317, 416, 540]
```

2026-12-10 171 → 2026-12-18 540（+369）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `eb7ee7fbe75c` · [字段定义](../../DATASET.md)*
