# teydra/OpenAutark

⭐ 64 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地运行的 AI 团队应用：经理 agent 分派任务给专家 agent 并汇报**

开源桌面应用（Electron/TypeScript），用户给一个目标后由 manager agent 生成清单并分派给可并行工作的 specialist agent，agent 可在授权下浏览网页、打开应用、操作文件。支持定时任务、任务归属查看、聊天干预与实时通话。模型接入方式包括通过 Codex 使用 ChatGPT 付费计划、通过 Claude Code 使用 Claude 付费计划、自有 API key 或本地模型。提供 Windows/macOS/Linux/Android 安装包与 iPhone 伴侣应用，桌面端开放本地 API 供脚本读写聊天、任务与记忆。计划推出付费 Enterprise 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- manager/specialist 多 agent 并行协作并汇报结果
- 经用户授权后可操作本机：浏览网页、打开应用、读写文件
- 接入通道：Codex（ChatGPT 计划）/Claude Code/API key/本地模型
- 桌面端开放本地 API，供脚本或自建应用读写与触发

## 适用场景

- 把一个目标拆给多个 agent 并行研究、起草、审阅
- 让 agent 在本机上代为操作应用和处理文件
- 设置定时任务让团队在电脑开机时自动执行
- 用脚本通过本地 API 驱动自己的 agent 工作流

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L9: - **Work in parallel.** Agents can research, draft and review different parts of a job at the same time, then combin
> L10: - **Hand off real work.** With your permission, agents can browse the web, open apps and work with files on your PC
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use a paid ChatGPT plan through Codex (Plus or highe

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 41 --> 66
    line [44, 43, 53, 56, 57, 58, 59, 61, 62, 64, 64]
```

2026-12-04 44 → 2027-01-02 64（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `5bbf3aac2883` · [字段定义](../../DATASET.md)*
