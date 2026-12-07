# Jaxton07/percho

⭐ 559 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Jaxton07/percho) · [官网](https://www.percho.org/) · 个人维护 · 中文 README

**给 Pi 编码代理用户的桌面 GUI 客户端：多会话与可视化工具审批**

以 Electron 桌面应用形式封装 Pi 编码代理（内嵌官方 Pi SDK，非 fork）：提供多会话聊天、每次工具调用的可视化审批门与按工具规则引擎、内置 subagent 并行任务、会话侧边栏与每轮 diff 面板、上下文蒸发压缩长会话、UI 插件与自定义主题、手机浏览器扫码跨设备监控会话。支持订阅登录（Claude Pro/Max 等）与多家 API key，数据存于 ~/.percho 与 Pi CLI 分离。面向偏好 GUI 的 Pi CLI 用户。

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

- 内嵌官方 Pi SDK 运行同一引擎，支持 Pi 的 TypeScript 扩展、技能与提示模板
- 每次工具调用的可视化审批门 + 按工具规则引擎
- 内置 subagent 定义与并行任务分发，可点开只读查看子会话
- QR 码跨设备：手机/平板浏览器监控会话并可远程审批

## 适用场景

- 在图形界面里管理多个 Pi 编码代理会话
- 逐条审批或按规则自动放行代理的工具调用
- 长会话中自动压缩陈旧工具输出以控制上下文预算
- 离开电脑时用手机查看并批准代理操作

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
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 457 --> 568
    line [466, 516, 518, 520, 523, 525, 528, 533, 537, 540, 542, 544, 545, 546, 548, 552, 555, 554, 556, 558, 559, 559]
```

2026-11-07 466 → 2026-12-07 559（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `433c42df9711` · [字段定义](../../DATASET.md)*
