# teydra/OpenAutark

⭐ 61 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地运行的 AI 团队桌面应用：管理者分派专员并行干活**

Electron 桌面应用（含 Android/iPhone 伴侣端），用户下达目标后由 manager agent 分派给多个 specialist agent 并行研究、起草、审阅并汇总回报。经用户许可后 agent 可浏览网页、操作本机应用与文件，支持定时例程、任务归属查看与实时语音通话。提供本地开放 API 供脚本读写聊天、任务与记忆。模型接入走 Codex（ChatGPT 计划）、Claude Code（Claude 计划）、自有 API key 或本地模型。Secure 模式按能力逐项收权，官方声明尚未经外部审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 并行协作：manager 分派、specialist 执行、结果合并回报
- agent 可在本机浏览网页、操作应用与文件，支持定时例程
- 本地开放 API：脚本或自建应用可读写会话、任务与记忆
- Secure/Trust AI 两种权限模式，Secure 按能力逐项开关

## 适用场景

- 给 AI 团队下达一个目标，让它并行研究、起草并汇报
- 定时执行例程任务（如每日汇总）
- 让 agent 经许可后代为操作本机应用与文件
- 通过手机伴侣端远程查看与配合 PC 上的任务

## 场景标签

`多智能体` `AI 助手` `GUI 自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L9: - **Work in parallel.** Agents can research, draft and review different parts of a job at the same time, then combin
> L163: |`apps/desktop/`|The Electron desktop app (TypeScript): agent runtime, UI, and the skills, prompts and modes it sh

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 41 --> 62
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 61, 61]
```

2026-11-30 42 → 2026-12-22 61（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `909be9276673` · [字段定义](../../DATASET.md)*
