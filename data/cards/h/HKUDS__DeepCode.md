# HKUDS/DeepCode

⭐ 16,947 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/HKUDS/DeepCode) · [官网](http://arxiv.org/abs/2512.07921) · 组织维护 · 中文 README

**开源编码 Agent：编辑代码、跑测试并续接中断任务**

面向需要多轮才能完成的代码修改任务：用户给出 Goal，Agent 编辑代码、运行命令与测试，将失败结果回传重试，并支持可选的独立评审、时间/Token 预算与自动停止。上下文经压缩后保留原始指令，Session 跨客户端（CLI/Web/Desktop/脚本）延续，本地后台服务保存会话、审批与清单。提供 Ask/Read only/Full access 三档权限与命令沙箱，会话本地存储、无产品遥测。安装用 uv，需 Python 3.12+ 与支持工具调用的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.8 天,年发版 12,33 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- Goal 机制：确认检查项、失败回传重试、独立评审与自动停止
- 四种客户端（Terminal/Web/Desktop/CI 脚本）共享项目、会话与 Skills
- 支持 MCP 服务器、本地插件、子 Agent 与 Git worktree 隔离
- 命令沙箱（Linux bubblewrap）与分级权限

## 适用场景

- 让 Agent 按规格修改模块并为每条规则补测试
- 终端开始任务后在浏览器中审查 diff 与测试结果
- 在 CI 中用 deepcode exec/loop 运行单轮或长任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: An open-source coding agent that edits code, runs tests and resumes interrupted tasks.
> L142: Give DeepCode a **Goal** when a change takes more than one turn. For example,
> L219: All four share projects, sessions, models, Skills, permissions, Goals and automations.

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/DeepCode 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16851 --> 16955
    line [16860, 16859, 16869, 16872, 16876, 16878, 16881, 16885, 16889, 16890, 16888, 16889, 16894, 16897, 16912, 16916, 16920, 16923, 16928, 16929, 16935, 16936, 16937, 16938, 16942, 16947]
```

2026-11-24 16,860 → 2026-12-23 16,947（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `afbdb72a0a39` · [字段定义](../../DATASET.md)*
