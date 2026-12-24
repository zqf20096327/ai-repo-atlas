# silent-rs/Tiangong

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/silent-rs/Tiangong) · 个人维护 · 中文 README

**个人 AI Agent 桌面终端：插件化宿主让 Agent 操作你的电脑**

基于 Rust 与 Tauri 的个人智能终端，桌面应用为核心形态，另提供 CLI 与 Server 无界面入口。主程序负责会话与 ReAct 循环、模型接入、插件运行时、沙箱与权限，以及 Bot 托管等外部接入。能力以官方插件形式提供：文件/命令/终端、嵌入式浏览器、Computer Use 桌面操控、持久 Subagent 协作、长期记忆、Cron 定时与 Webhook 触发；用户也可在对话中自建 WASM/TypeScript/纯 UI 插件。面向个人日常工作流（资料整理、网页操作、自动化、远程协作），重要数据保存在本地，执行受操作系统级沙箱约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Computer Use 插件让 Agent 通过截图注入与系统级键鼠合成操作原生桌面应用
- 繁星（Stars）动态 UI 引擎支持插件在宿主允许的任意位置插入、替换或叠加界面
- 持久 Subagent 多智能体协作：独立身份、记忆与三种 Workspace 写入策略
- 沙箱按平台实现（macOS Seatbelt/Linux bubblewrap/Windows AppContainer），受保护进程可信启动

## 适用场景

- 让 Agent 代为操作微信、飞书、系统设置等桌面应用完成任务
- Agent 与用户共用同一浏览器页面，处理需登录态的后台与表单填写
- 通过飞书/微信/QQ Bot 在移动端远程控制家中电脑上的天工
- 用 Cron 定时或 Webhook 触发驱动 Agent 执行周期性任务

## 场景标签

`AI 助手` `GUI 自动化` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: > 以插件为核心的个人 AI Agent 宿主。插件为 Agent 提供工具，也能借助繁星（Stars） 动态扩展你与 Agent 协作的界面。
> L9: 天工是一个基于 Rust、Tauri 和 silent 构建的个人智能终端，以桌面应用为核心形态，同时提供 CLI 与 Server 等无界面运行方式接入脚本、服务或外部消息通道。主程序负责会话与 ReAct 循环、模型接入、插件运
> L90: 天工面向的不只是编程，而是资料整理、研究分析、内容创作、网页操作、日常自动化和远程协作等广泛场景。能力通过插件持续扩展，模型可以自由配置，重要数据保存在本地，执行过程由明确的权限和沙箱边界约束。

## 星数曲线

```mermaid
xychart-beta
    title "silent-rs/Tiangong 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 51 --> 55
    line [52, 53, 52, 53, 54, 53, 53]
```

2026-11-25 52 → 2026-12-24 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `fb0aa714f48c` · [字段定义](../../DATASET.md)*
