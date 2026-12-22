# kumarjayaranga/Agent-Pepa

⭐ 16 · HTML · 推送 2026-12-09 · [GitHub](https://github.com/kumarjayaranga/Agent-Pepa) · 个人维护

**个人 AI 助手运行舱：在自家 PC 上以复古控制台运行 Claude Code**

fan-made 的个人项目，把 Linux（Windows 下经 WSL2）机器变成动画风格的超级计算机控制室，驱动 Claude Code 作为个人 AI 助手。提供三种入口：Telegram（含本地语音转文字）、WhatsApp（whatsapp-web.js 非官方桥接）与浏览器 Control Room，共享同一会话；界面以 2D 地图、life points（上下文余量）、energy（费用与套餐限额）、X.A.N.A. 监视器呈现运行状态。支持 GPT/Gemini 备用大脑自动回退、消息中插话纠错、队列、提醒与后台任务。核心服务为纯 stdlib Python，无构建步骤；需自备 Claude 订阅，WhatsApp 号码存在被封风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Telegram / WhatsApp / 网页三入口共享一个会话，Web 服务仅监听 127.0.0.1
- 流式展示 claude -p 输出：子代理步骤、2D 地图、任务队列与计时
- GPT (Codex CLI) 与 Gemini 备用大脑，限额或故障时自动回退并自动恢复
- X.A.N.A. 监视器将限额阻断、任务失败、磁盘压力等转为地图上可自清除的红塔

## 适用场景

- 在手机 Telegram 上随时给家中的 Claude Code 派活并插话纠错
- 以可视化面板监控 AI 代理的子任务、费用与套餐限额
- 给个人助手设置跨重启存续的提醒与后台任务
- 浏览器里用 live Linux 桌面让代理操作 GUI 应用

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Agent Pepa** turns your PC into a *Code Lyoko*-inspired supercomputer control room for a personal AI agent.
> L27: - **Watch the work live:** streams `claude -p --output-format stream-json`, shows each helper/subagent step as it
> L99: - The agent is powered by Anthropic's Claude via the Claude Code CLI; you need your own Claude plan.

## 星数曲线

```mermaid
xychart-beta
    title "kumarjayaranga/Agent-Pepa 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 16, 16]
```

2026-12-05 10 → 2026-12-22 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `510c909470c4` · [字段定义](../../DATASET.md)*
