# Jaxton07/percho

⭐ 572 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Jaxton07/percho) · [官网](https://www.percho.org/) · 个人维护 · 中文 README

**Pi 编码 agent 的可定制桌面 GUI 客户端，多会话与可视化工具审批**

基于 Electron 的桌面 GUI，在主进程中嵌入官方 Pi SDK（@earendil-works/pi-coding-agent），与 Pi CLI 运行同一引擎，定位为偏好图形界面而非终端界面的用户。功能包括多会话聊天与项目/会话侧栏、按工具调用的可视化权限审批（配每工具规则引擎）、内置 subagent 与并行任务分发、UI 插件与桌面宠物叠加层、上下文陈旧化压缩、每轮 diff 侧栏与 SSH 会话媒体内联显示。提供 macOS/Windows/Linux 预编译安装包，开发需 Node.js ≥22.19。声明为社区项目，与 Pi 团队无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入官方 Pi SDK，非 fork 非重实现，与 Pi CLI 同引擎
- 可视化工具审批 dock 加每工具规则引擎
- 内置 subagent 定义与并行任务 fan-out，可只读查看子会话
- 支持 Pi 的 TypeScript 扩展、skills 与提示模板

## 适用场景

- 用图形界面同时管理多个 Pi 编码 agent 会话
- 逐条审批或拒绝 agent 的工具调用
- 通过手机/平板浏览器扫码远程监控会话进度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Highly customizable desktop GUI for the Pi coding agent — the same engine as the Pi CLI, in a clean visual interfac
> L37: Percho embeds the official Pi SDK (`@earendil-works/pi-coding-agent`) in the Electron main process. It is **not a f
> L43: And for those who prefer a GUI over a TUI:

## 星数曲线

```mermaid
xychart-beta
    title "Jaxton07/percho 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 537 --> 575
    line [540, 542, 544, 545, 546, 548, 552, 555, 554, 556, 558, 559, 558, 563, 565, 566, 569, 571, 572]
```

2026-11-18 540 → 2026-12-17 572（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ba30f687a823` · [字段定义](../../DATASET.md)*
