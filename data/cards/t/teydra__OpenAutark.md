# teydra/OpenAutark

⭐ 64 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地运行的 AI agent 团队桌面应用：管理者分派专家并行干活**

Electron 桌面应用，在用户 PC 上运行一个 AI 团队：管理者接收目标后把任务分派给专家 agent，可并行研究、起草与审阅后汇总结果。经用户许可后 agent 能浏览网页、打开应用、操作文件，支持定时任务、任务归属查看、聊天纠偏与实时通话。模型接入方式包括通过 Codex 使用 ChatGPT 套餐、通过 Claude Code 使用 Claude 套餐、自有 API key 或本地模型。应用开放本地 API 供脚本读写聊天、任务与记忆。提供 Windows/macOS/Linux 安装包与 Android/iOS 伴侣应用，规划中的企业版另行收费，本版保持 Apache-2.0 免费。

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

- 管理者-专家多 agent 并行分工，任务归属可见
- agent 经许可后可操作浏览器、应用与本地文件
- 支持 Codex/Claude Code/自有 API key/本地模型接入
- 开放本地 API，脚本可读取会话、任务与记忆并触发工作

## 适用场景

- 一句话下达目标，由 agent 团队并行研究并汇总产出
- 定时执行例行动作，如定期收集资料或发布内容
- 通过手机伴侣应用远程查看和指挥 PC 上的 agent 团队
- 用本地 API 把 agent 团队接入自己的脚本或应用

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L10: - **Hand off real work.** With your permission, agents can browse the web, open apps and work with files on your PC
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 40 --> 66
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 61, 62, 64, 64]
```

2026-12-01 42 → 2026-12-30 64（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `585b18c97181` · [字段定义](../../DATASET.md)*
