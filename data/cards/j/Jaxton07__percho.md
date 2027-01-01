# Jaxton07/percho

⭐ 598 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Jaxton07/percho) · [官网](https://www.percho.org/) · 个人维护 · 中文 README

**为 Pi coding agent 提供桌面 GUI 客户端，支持多会话与可视化工具审批**

基于 Electron 的桌面应用，内嵌官方 Pi SDK（@earendil-works/pi-coding-agent），与 Pi CLI 运行同一引擎，非 fork 或重实现。面向偏好图形界面的编码 agent 用户，提供多会话聊天、可视化工具调用审批（含规则引擎）、内置 subagents、UI 插件、自定义主题与背景。数据存于 ~/.percho/agent/，与 Pi CLI 目录分离。支持订阅登录（OAuth）与多家 API key，可通过自定义 base URL 接中继网关。提供 macOS/Windows/Linux 预构建安装包；源码开发需 Node.js >= 22.19。为社区项目，与 Pi 团队无隶属关系。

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

- 内嵌官方 Pi SDK，运行与 Pi CLI 相同引擎
- 可视化工具调用审批与按工具的规则引擎
- 内置 subagents 与并行任务分发
- 本地离线语音朗读与听写（Matcha/X-ASR 模型）

## 适用场景

- 在图形界面而非终端中使用 Pi coding agent
- 逐条审批或拒绝 AI 的工具调用
- 通过手机浏览器跨设备监控编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L37: Percho embeds the official Pi SDK (`@earendil-works/pi-coding-agent`) in the Electron main process. It is **not a f
> L41: - **Providers** — subscriptions (Claude Pro/Max, ChatGPT Plus/Pro Codex, GitHub Copilot, logged in via an in-app OA
> L91: Prerequisites: **Node.js >= 22.19**.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `78afeae3dec8` · [字段定义](../../DATASET.md)*
