# teydra/OpenAutark

⭐ 61 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 组织维护

**本地运行的 AI 团队桌面应用：经理把目标分派给并行工作的专家 agent**

Electron 桌面应用，用户给出目标后由一个 manager agent 将任务分派给多个可并行工作的专家 agent；agent 在获得许可后可浏览网页、打开应用、操作文件，支持定时例程、任务归属展示、聊天干预与实时通话。本地优先，桌面应用暴露一个本地 API 供脚本或自建应用读写聊天、任务与记忆。多平台分发安装包（Windows/macOS/Linux/Android/iPhone），支持 Apache-2.0 开源，另有面向企业的付费 Enterprise 版本计划。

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

- manager 分派任务给并行工作的专家 agent 并汇总结果
- agent 经许可后可浏览网页、操作应用与文件（computer-use）
- 开放本地 API：脚本可读取聊天/任务/记忆并启动工作
- 两种安全模式：Trust AI 全权模式与逐能力开关的 Secure 模式

## 适用场景

- 在本地把一个目标拆解并交给多个 agent 并行完成
- 让 agent 在授权范围内代替我操作电脑上的应用和文件
- 定时安排例程任务让团队在我开机时自动执行
- 用手机作为配套端连接并查看 PC 上的 AI 团队进展

## 场景标签

`多智能体` `AI 助手` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L9: - **Work in parallel.** Agents can research, draft and review different parts of a job at the same time, then combin
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 41 --> 62
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 61, 61]
```

2026-11-30 42 → 2026-12-23 61（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ced4d7f11091` · [字段定义](../../DATASET.md)*
