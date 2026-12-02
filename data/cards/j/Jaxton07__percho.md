# Jaxton07/percho

⭐ 554 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Jaxton07/percho) · [官网](https://www.percho.org/) · 个人维护 · 中文 README

**给 Pi 编码 agent 的桌面 GUI：多会话聊天与可视化工具审批**

以 Electron 桌面应用封装官方 Pi SDK（@earendil-works/pi-coding-agent），运行与 Pi CLI 相同的引擎，自称非 fork 也非重新实现。提供多会话聊天、逐条工具调用可视化审批（含按工具规则引擎）、内置 subagent 与并行任务、上下文压缩、每轮 diff 侧栏、UI 插件与自定义主题；支持从手机浏览器扫码监控会话。用户需自备订阅账号（Claude Pro/Max、ChatGPT、GitHub Copilot）或各家 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入官方 Pi SDK，与 Pi CLI 同引擎，兼容其 TypeScript 扩展、技能与提示模板
- 可视化工具审批门（逐条批准/拒绝 + 每工具规则引擎）
- 内置 subagent、并行任务分发与上下文蒸发（陈旧工具输出压缩为存根）
- 跨设备：手机/平板浏览器扫码监控会话，可远程发送提示与审批

## 适用场景

- 在图形界面里同时管理多个 Pi 编码 agent 会话
- 逐条审查并批准 agent 的工具调用
- 通过插件和主题定制 agent 工作台外观

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Highly customizable desktop GUI for the Pi coding agent — the same engine as the Pi CLI, in a clean visual interfac
> L37: Percho embeds the official Pi SDK (`@earendil-works/pi-coding-agent`) in the Electron main process. It is **not a f
> L41: - **Providers** — subscriptions (Claude Pro/Max, ChatGPT Plus/Pro Codex, GitHub Copilot, logged in via an in-app OA

## 星数曲线

```mermaid
xychart-beta
    title "Jaxton07/percho 星数(近 23 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 458 --> 563
    line [496, 501, 502, 504, 466, 516, 518, 520, 523, 525, 528, 533, 537, 540, 542, 544, 545, 546, 548, 552, 555, 554, 554]
```

2026-10-30 496 → 2026-12-02 554（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ffb040822b8c` · [字段定义](../../DATASET.md)*
