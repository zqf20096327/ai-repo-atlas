# hhyqhh/inno-agent

⭐ 1,693 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/hhyqhh/inno-agent) · [官网](https://hhyqhh.github.io/inno-agent-website) · 个人维护 · 中文 README

**面向个人学习者的 AI 学习助手：分层记忆+调度+练习实验室**

基于 Pi coding-agent SDK 构建的单用户学习 agent，不改内核、通过注册工具与扩展钩子实现教学行为。核心机制是三层记忆：L1 学习者画像（可编辑、需证据支撑）、L2 原生 wiki 知识库（BM25+知识图混合检索、PDF/Office/图片摄取）、L3 会话记录（SQLite FTS5 索引、跨会话检索）。配 cron 调度器、飞书/微信个人 IM 通道与带浏览器终端的 Practice Lab。明确非目标：无多用户并发、无鉴权与租户隔离，团队场景需每人一实例。提供桌面（Electron）、Web UI、终端 CLI 三种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- L1/L2/L3 三层记忆：学习者画像、wiki 知识库、跨会话召回
- 自然语言创建 cron 任务，飞书原生+微信通道接入
- 权限层（allow/ask/deny）与可选 OS 级沙箱双护栏
- 桌面版支持计算机操作（辅助功能树观察+审批卡控制）

## 适用场景

- 让 AI 持续跟踪我的学习进度并生成练习与复习计划
- 把课件 PDF/文档导入个人知识库供 agent 检索问答
- 通过飞书或微信接收 agent 的主动提醒与对话
- 在浏览器终端的 Practice Lab 里练习编程并获得反馈

## 场景标签

`Agent 记忆` `知识库管理` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L18: Inno Agent is a single-learner companion that organizes long-term learning support into three explicit memory layer
> L28: General-purpose coding agents optimize for open-ended software engineering. Education is a different target: the va
> L57: - 🔌 **Pluggable providers** — any `openai-completions` or `anthropic-messages` endpoint (Anthropic, OpenAI, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "hhyqhh/inno-agent 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1392 --> 1720
    line [1419, 1437, 1444, 1456, 1468, 1480, 1494, 1510, 1519, 1530, 1533, 1538, 1543, 1550, 1567, 1585, 1590, 1602, 1613, 1624, 1639, 1652, 1663, 1675, 1684, 1693, 1693]
```

2026-11-08 1,419 → 2026-12-08 1,693（+274）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0757aa903c78` · [字段定义](../../DATASET.md)*
