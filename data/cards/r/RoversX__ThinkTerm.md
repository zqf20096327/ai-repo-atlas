# RoversX/ThinkTerm

⭐ 269 · Rust · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/RoversX/ThinkTerm) · [官网](https://closex.org/thinkterm/) · 个人维护 · 中文 README

**基于 WezTerm 的多端终端复用器，可跨设备接管 AI agent 会话**

以 Rust 编写的终端复用器，构建于 WezTerm 之上：mux 服务器持有会话、标签页与分屏，客户端断开后会话继续运行，可从桌面端、TUI、浏览器、iOS/Android 重新接入。桌面端通过 GPU 绘制界面，不使用 Electron 或内嵌 Web 视图，并提供与 WezTerm/kitty/Ghostty 的吞吐基准数据。面向在多台机器上并行运行 shell 与编码 agent 的开发者，含 Agent 状态面板、SSH/Mosh 远程会话、内置 Tailscale、文件浏览与 Markdown 笔记。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mux 服务器持有会话，多客户端（桌面/TUI/浏览器/移动端）可同时接入
- Agents 面板汇总已识别的编码 agent 及其工作状态，可在设置中禁用
- 基于 WezTerm 的终端核心：连字、真彩、内联图像、copy mode、shell integration
- 插件 SDK（Rust）与 CLI 自动化命令（send-text/get-text/wait 等）

## 适用场景

- 在多台机器上并行管理 shell 与多个 AI agent 会话
- 断开连接后回到同一构建或 agent 任务继续工作
- 通过 SSH/Mosh 在远程主机上使用带分屏的持久会话
- 在手机或浏览器上接管桌面终端里的运行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: A superfast terminal multiplexer built on top of WezTerm.
> L145: - **Agent status.** The Agents panel brings recognized coding agents into one list with their work status and proj
> L103: Running several agents across different projects quickly turns a tab bar into a guessing game: which session is wo

## 星数曲线

```mermaid
xychart-beta
    title "RoversX/ThinkTerm 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 197 --> 276
    line [203, 237, 241, 244, 246, 247, 249, 250, 249, 253, 256, 257, 258, 262, 263, 264, 266, 269, 270, 269, 269]
```

2026-11-07 203 → 2026-12-07 269（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ef855a72c566` · [字段定义](../../DATASET.md)*
