# understudy-ai/understudy

⭐ 469 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/understudy-ai/understudy) · [官网](https://understudy-ai.github.io/understudy/) · 组织维护 · 中文 README

**本地开源 AI agent：一条指令操作整台电脑（GUI/浏览器/终端/消息）**

运行于 macOS 的本地通用 agent，在单一 agent 循环内混合多条执行路线：GUI 自动化（8 工具+截图 grounding，主模型与 grounding 模型双模型架构）、Playwright 浏览器控制、本地 shell、web 搜索、跨会话语义记忆、8 个消息通道适配器（Telegram/Discord/Slack 等）与定时任务。支持示教功能：演示一次即提取意图生成可复用 SKILL.md，重放时自动泛化；并提供 playbook/worker/skill 三类工作区工件编排多阶段流水线。采用 BYOM（自带模型），演示数据默认本地存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 统一桌面运行时：GUI、浏览器、shell、web、记忆、消息、调度在单会话内混合执行
- 示教一次提取意图而非坐标，技能可承受 UI 改版与换应用
- playbook 编排确定性 worker 与 agentic skill 子会话流水线
- 8 个内置消息通道，支持手机远程派发任务到桌面

## 适用场景

- 一条指令完成调研+建页+发消息等多步任务
- 手机上通过 Telegram 远程让 Mac 上的 agent 干活
- 示教一次后用自然语言重放重复性桌面操作
- 从 App Store 到 YouTube 的自动化内容生产流水线

## 场景标签

`GUI 自动化` `浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L13: Open-source local AI agent that operates your entire computer — GUI, browser, shell, messaging — from a single inst
> L136: Understudy is not just a GUI clicker. It's a unified desktop runtime that mixes every execution route your compute
> L43: Teach a task by demonstrating it once. Understudy learns the **intent**, not the coordinates — so the skill survive

## 星数曲线

```mermaid
xychart-beta
    title "understudy-ai/understudy 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05", "2026-12-09"]
    y-axis "stars" 463 --> 471
    line [464, 466, 467, 468, 469, 470, 469, 469]
```

2026-11-10 464 → 2026-12-09 469（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7993a0f4b84e` · [字段定义](../../DATASET.md)*
