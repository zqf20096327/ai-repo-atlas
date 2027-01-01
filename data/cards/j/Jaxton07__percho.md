# Jaxton07/percho

⭐ 598 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Jaxton07/percho) · [官网](https://www.percho.org/) · 个人维护 · 中文 README

**Pi 编程 agent 的桌面 GUI 客户端：多会话与可视化工具审批**

基于 Electron 的桌面应用，在主进程嵌入官方 Pi SDK（@earendil-works/pi-coding-agent），与 Pi CLI 使用同一引擎，声明非 fork 也非重新实现。提供多会话聊天、按工具规则引擎的可视化权限审批、内置 subagent 与并行任务分发、上下文陈旧输出的自动压缩、会话分叉与每轮 diff 侧栏、SSH 会话内媒体内联渲染，并支持手机浏览器扫码监控会话。提供 macOS/Windows/Linux 预构建安装包，开发需 Node.js >= 22.19。社区项目，非 Pi 团队官方出品。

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

- 嵌入官方 Pi SDK，与 Pi CLI 同引擎，支持其 TypeScript 扩展、skills 与提示模板
- 可视化工具审批：逐条批准/拒绝，底层按工具规则引擎驱动
- 内置 subagent（含 scout）与并行任务分发、运行卡片只读查看
- 上下文蒸发机制：陈旧工具输出压缩为 stub 以控制长会话预算

## 适用场景

- 偏好图形界面使用 Pi 编程 agent 而非终端 TUI
- 逐条审批 agent 的每个工具调用并按规则自动放行
- 通过手机或平板浏览器扫码远程监控会话进度
- 为 Pi 配置 Claude/OpenAI 等订阅或 API key 及中转网关

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Highly customizable desktop GUI for the Pi coding agent — the same engine as the Pi CLI, in a clean visual interfac
> L37: Percho embeds the official Pi SDK (`@earendil-works/pi-coding-agent`) in the Electron main process. It is **not a f
> L41: - **Providers** — subscriptions (Claude Pro/Max, ChatGPT Plus/Pro Codex, GitHub Copilot, logged in via an in-app OA

## 星数曲线

```mermaid
xychart-beta
    title "Jaxton07/percho 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 550 --> 602
    line [554, 556, 558, 559, 558, 563, 565, 566, 569, 571, 572, 575, 579, 580, 583, 586, 588, 591, 592, 596, 598, 598]
```

2026-12-02 554 → 2027-01-01 598（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `43c710e7ec43` · [字段定义](../../DATASET.md)*
