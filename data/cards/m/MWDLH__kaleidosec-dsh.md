# MWDLH/kaleidosec-dsh

⭐ 15 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/MWDLH/kaleidosec-dsh) · 个人维护 · 中文 README

**给 dsh Agent 注入渗透测试决策协议的插件**

以 npm bundle 分发的 dsh 插件，为 dsh Agent 提供渗透测试决策模式：不提供扫描器与工具编排，而是把决策协议写进 persona.prefix——覆盖证据分级、路径取舍与止损、可执行复现的发现契约五步循环，执行始终交给宿主 Agent。带 14 个攻击面/能力域的路由卡、高危操作真人确认边界与命令级兜底拒绝，state.json 支持中断恢复。适配目标锁定 @deepseek-ai/dsh 0.2.2-rc.5，选中预设才注入，不设默认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五步决策循环（观察/判断/动作/结果/决策）与 state.json 中断恢复
- 14 个域路由卡：Web/API、移动端、内网/AD、云/容器、AI 安全等
- 高危操作须真人逐次确认，附命令级兜底拒绝与审计记录
- 发现契约：每条发现须带可执行复现与误报三查

## 适用场景

- 红队演练中约束 AI Agent 的渗透路径取舍与节奏
- 授权安全评估中生成带复现步骤的验证发现报告
- 团队为 AI 辅助渗透设定高危操作确认边界

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: Kaleidosec-dsh 是给 dsh Agent 的**渗透测试决策模式**。它不提供扫描器、不编排工具、不预置 payload 库；它注入的是一套决策协议——如何评估目标、如何取舍路径、如何用证据支撑每一步、何时收手。执行始
> L12: 本仓库是 Kaleidosec 的 dsh 适配版（`@deepseek-ai/dsh` 0.2.2-rc.5）：以 npm bundle 分发，一条预设行把写进 `persona.prefix` 的完整协议装进 dsh——**选

## 星数曲线

```mermaid
xychart-beta
    title "MWDLH/kaleidosec-dsh 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 16
    line [5, 8, 9, 11, 12, 15, 15]
```

2026-12-17 5 → 2026-12-25 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `41511638be41` · [字段定义](../../DATASET.md)*
