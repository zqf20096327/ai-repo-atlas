# Peteroooooooo/remote-control

⭐ 1,058 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Peteroooooooo/remote-control) · [官网](https://peteroooooooo.github.io/remote-control/) · 个人维护 · 中文 README

**免账号跨平台远程桌面/终端工具，支持 AI Agent 操控**

基于 Rust 与 iroh 的免账号跨平台远程控制工具，覆盖 Windows/macOS/Linux 桌面互控及 Android/iOS/HarmonyOS NEXT 主控，提供远程桌面、远程终端、双向文件传输、虚拟屏、隐私屏与手柄直通等能力。网络层采用 QUIC + BBRv3，支持局域网直连、EasyTier 组网插件与自建 rc-relay 中转。AI 部分：安装 Skill 后 Claude Code / Codex 可经 CLI 看屏、读控件树并点击打字，或远程跑命令传文件；Agent 提权默认受「我的设备」确认机制与日志限制。大版本迭代不保证向后兼容。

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

- 原生 AI Agent 集成：一键安装 Skill 供 Claude Code / Codex 操控桌面与远程执行
- 4K 144 fps、H.264/HEVC/4:4:4 编码与多标签会话/多屏副窗
- QUIC + BBRv3 + 动态 FEC，支持 EasyTier 组网与自建 rc-relay 中转
- 全 6 端双向文件传输，支持断点续传与离线队列

## 适用场景

- 跨平台远程办公与设备互控
- 让 Claude Code 跨电脑看屏点按、跑命令、传文件
- 复杂网络下通过自建中转或 EasyTier 组网远程访问
- 手机/平板当导播台控制电脑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L33: - **原生 AI Agent 与命令行**：一键安装 Skill，让 Claude Code / Codex 直接**看屏幕操控桌面软件**（Windows UIA3、macOS AX、Linux AT-SPI2 + Wayla
> L136: 主控端 **「设置 → AI 集成 → 配置 AI Skills → 安装」**，Claude Code / Codex 即可跨电脑干活：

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a272ab56fe27` · [字段定义](../../DATASET.md)*
