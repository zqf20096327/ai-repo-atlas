# teydra/OpenAutark

⭐ 61 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地运行的 AI 团队桌面应用：管理者委派专家 agent 并行干活**

Electron 桌面应用，把一个目标交给本地 AI 团队：manager agent 将工作拆分并委派给可并行研究、起草、审查的专家 agent，经许可后可浏览网页、打开应用、操作文件，支持定时任务与实时通话。本地开放 API 供脚本读取聊天、任务与记忆并启动工作。模型接入方式包括经 Codex 使用 ChatGPT 计划、经 Claude Code 使用 Claude 计划、自有 API key 或本地模型。提供 Windows/macOS/Linux 安装包与 Android/iPhone 伴侣端，Apache-2.0 许可。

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

- manager 委派专家 agent 并行工作并汇总结果
- 经许可后可浏览网页、操作应用与文件（computer use）
- 本地开放 API，无连接器即可读取与驱动应用
- 两种安全模式：Trust AI 与按能力开关的 Secure mode

## 适用场景

- 在本地 PC 上让 agent 团队并行完成研究、起草与审查任务
- 定时例程任务，PC 开机时自动执行
- 用手机远程连接并查看 PC 上 agent 的工作进展

## 场景标签

`多智能体` `AI 助手` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L9: - **Work in parallel.** Agents can research, draft and review different parts of a job at the same time, then combin
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p
> L17: your PC answers one plain local API – the same calls and events its own window uses – so a script or your own app c

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 41 --> 62
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 61]
```

2026-11-30 42 → 2026-12-21 61（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d3d91540ce84` · [字段定义](../../DATASET.md)*
