# teydra/OpenAutark

⭐ 64 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地多 agent 团队应用：管理者分派专家并行完成任务**

运行在个人 PC 上的开源 AI 团队桌面应用：一个管理者 agent 将目标拆解并分派给多个专家 agent，各 agent 可并行研究、起草与审阅，在用户许可下浏览网页、打开应用、操作本地文件，并支持定时例程与实时通话。模型接入方式包括通过 Codex 使用 ChatGPT 订阅、通过 Claude Code 使用 Claude 订阅、自有 API key 或本地模型。提供 Windows/macOS/Linux 安装包、Android APK 与 iPhone 伴侣应用，桌面端暴露本地 API 供脚本驱动。计划中的企业版收费，本仓库版本保持免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理者分派任务给专家 agent 并行协作，任务归属在界面可见
- 经许可后 agent 可浏览网页、打开应用、操作本地文件
- 支持 ChatGPT/Claude 订阅、自有 API key 或本地模型接入
- 桌面应用暴露本地 API，脚本可读取会话并启动任务

## 适用场景

- 给一个目标让本地 agent 团队并行完成调研、起草与审阅
- 安排定时例程让 agent 在电脑开机时自动执行
- 用 Android 手机连接 PC 上的公司或独立运行
- 通过本地 API 用脚本控制 agent 团队

## 场景标签

`多智能体` `AI 助手` `GUI 自动化` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `2b0950147634` · [字段定义](../../DATASET.md)*
