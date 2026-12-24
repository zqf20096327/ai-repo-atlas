# Peteroooooooo/remote-control

⭐ 792 · Rust · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Peteroooooooo/remote-control) · 个人维护 · 中文 README

**免账号跨平台远程桌面/终端工具，含 AI Agent 控制接入**

基于 Rust 与 iroh 的开源远程控制工具，覆盖 Windows/macOS/Linux 桌面互控与 Android/iOS 主控，提供最高 4K/144fps 画面、双向文件传输、隐私屏、虚拟屏、手柄与虚拟键鼠等功能。免注册登录，连接以直连/打洞为主，可经 EasyTier 插件组网或自建 rc-relay 中转（Docker 部署，UDP 被封自动回退 TCP）。AI 部分：安装 AI Skills 后 Claude Code/Codex 可远程截屏识别界面元素并点击操作（仅 Windows 被控），以及远程跑命令、传文件；AI 提权需显式 --admin。macOS/Linux/iOS 为测试版。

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

- Windows/macOS/Linux 互控，最高 144 fps、4:4:4，双向文件与文本传输
- Android/iOS 作主控的导播台、触控板/直触模式与虚拟手柄/键鼠
- AI Skills 安装后 Claude Code / Codex 可跨电脑操控图形界面与终端
- 内置 EasyTier 插件组网与自建 rc-relay 中转，全链路 QUIC 加密

## 适用场景

- 在手机/平板上远程操控家中或公司电脑
- 让 Claude Code 等 AI Agent 远程操作没有命令行的图形软件
- 远程执行命令、传输文件与批量部署 Windows 被控机
- 自建中转在受限网络环境下保持设备互联

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  开源、免账号的跨平台远程桌面、终端与 AI Agent 控制工具
> L28: - **原生 AI Agent 与命令行**：一键装好 Skill，Claude Code / Codex 就能跨电脑干两件事——**像人一样直接看屏幕点桌面软件**（截屏、识别按钮、点击输入，无需命令行），以及**远程跑命令、传
> L118: 主控端打开 **「设置 → AI 集成 → 配置 AI Skills → 安装」**，Claude Code / Codex 就能直接跨电脑干活（「我的设备」免确认），主要分两块：

## 星数曲线

```mermaid
xychart-beta
    title "Peteroooooooo/remote-control 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 109 --> 854
    line [171, 180, 193, 200, 219, 317, 416, 540, 625, 669, 699, 732, 762, 792]
```

2026-12-10 171 → 2026-12-24 792（+621）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `8ead14254726` · [字段定义](../../DATASET.md)*
