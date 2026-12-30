# riba2534/happyclaw

⭐ 855 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/riba2534/happyclaw) · [官网](https://happyclaw.cc/) · 个人维护

**自托管多用户的 Claude Code 智能体工作台**

基于 Claude Agent SDK for TypeScript 的自托管服务，把 Claude Code 运行时封装为多用户长期在线服务：智能体可在宿主机或 Docker 沙箱读写文件、执行命令、调用 MCP 与 Skills，并通过 Web/PWA 及飞书、Telegram、QQ、钉钉、微信、企业微信、Discord、WhatsApp 八种消息渠道接入。提供智能体/工作区/会话三层模型、计划自动化、工作区记忆、用量统计与 RBAC 等治理能力。要求 Node.js 22+ 与 GNU Make，多人部署需 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种 IM 渠道与 Web 统一接入，任务结果可主动送回消息渠道
- 宿主机与 Docker 容器双执行模式，多用户权限与上下文隔离
- 支持 Anthropic 官方、ChatGPT 订阅及 20 余家厂商预设与自定义兼容端点
- Cron/间隔计划自动化，带停止条件、安静模式与撞额度自动继续

## 适用场景

- 在飞书/Telegram 等聊天工具中长期使用同一套 Claude Code 智能体
- 团队自托管多用户 Agent 平台，普通成员在沙箱中隔离运行
- 定时自动化任务：检查新剧集、巡检、报告等周期性工作

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L34: HappyClaw 是一个基于 Claude Agent SDK for TypeScript 的自托管 AI 智能体系统。它把完整的 Claude Code 运行时封装成一个可持续运行的多用户服务，让你可以从浏览器、飞书、Tel
> L41: - **智能体优先工作台** — 智能体管身份和能力，工作区管文件与执行环境，会话管对话上下文，产品层级清晰。
> L55: |**模型提供商**|Anthropic 官方、ChatGPT 订阅、20 余家厂商预设与自定义兼容端点，一个连接多个模型，轮询/加权/故障转移|

## 星数曲线

```mermaid
xychart-beta
    title "riba2534/happyclaw 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-30"]
    y-axis "stars" 848 --> 856
    line [849, 850, 852, 853, 851, 852, 853, 854, 853, 855]
```

2026-12-01 849 → 2026-12-30 855（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `61b5f549f056` · [字段定义](../../DATASET.md)*
