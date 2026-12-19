# withoutthem/agent_king

⭐ 5 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/withoutthem/agent_king) · 个人维护

**macOS 桌面应用：编排 Claude Code/Codex 工人并行完成 TODO 任务**

包含 4 个技能（/distribute、/start、/check、/audit）和一个 Electron 桌面应用。工作流：用户在 docs/TODO.md 写任务行，distribute 会话按文件不重叠原则分组并生成 harness 工单，N 个 Claude Code 或 Codex Worker 会话并行实现并自检，audit 会话整轮审计出报告，人工审阅后提交。会话间互不通信，仅通过 harness 文件交接。应用用 Ghostty/zellij 窗格启动并监控会话（一窗最多 8 格）。macOS Apple Silicon 为主平台，Windows x64 为实验性，不支持 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /distribute 按文件不重叠拆分任务并为每组生成 harness 工单
- 多 Worker 会话并行实现，各自自检（/check），整轮审计（/audit）出报告
- 桌面应用一键启动并监控所有会话，Ghostty 窗口内 zellij 窗格展示（最多 8 格）
- 可仅用技能无应用运行，也可选用 Codex CLI 作为 Worker

## 适用场景

- 只写 TODO 清单就让多个 agent 会话并行完成编码任务
- 一轮多会话开发结束后生成整轮审计报告再提交
- 在一个屏幕上集中监控多个编码 agent 会话的进度

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L33: This repository contains the **4 skills** that make up the flow, and **AgentKing**, a desktop app that launches and
> L62: - Each step is a separate Claude Code (or Codex) session. Sessions do not talk to each other; they pick up the work
> L64: - With the AgentKing app, ③ · ④ · ⑥ each start with one button, and you watch every session on one screen. Each ste

## 星数曲线

```mermaid
xychart-beta
    title "withoutthem/agent_king 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-19"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-12 4 → 2026-12-19 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `06538083a030` · [字段定义](../../DATASET.md)*
