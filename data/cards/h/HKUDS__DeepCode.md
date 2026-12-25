# HKUDS/DeepCode

⭐ 16,951 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/HKUDS/DeepCode) · [官网](http://arxiv.org/abs/2512.07921) · 组织维护 · 中文 README

**开源编码 Agent：编辑代码、跑测试、恢复中断任务**

以本地服务为核心的编码 Agent 框架，提供 TUI、Web、Desktop 与脚本/CI 四种客户端，共享项目、会话、模型、Skills、权限与 Goal。核心机制包括：完成校验（运行用户确认的检查并回传失败重试）、可选独立评审者、上下文压缩中保留原始指令、会话跨客户端与重启恢复、时间/Token 预算与停滞自动停止。通过 uv 安装，需 Python 3.12+，Linux 沙箱依赖 bubblewrap。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.8 天,年发版 12,33 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- Goal 机制：确认检查项、失败回传重试、预算限制与自动停止
- TUI/Web/Desktop/CI 四客户端共享会话与批准状态
- 支持 Skills、记忆、MCP 工具目录与工具权限控制
- 会话压缩、恢复与跨客户端延续

## 适用场景

- 让 Agent 跨多轮完成模块改动并自动跑测试验证
- 在终端启动任务、在浏览器里审查 diff
- 在 CI 脚本中运行单轮或长时任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: An open-source coding agent that edits code, runs tests and resumes interrupted tasks.
> L165:  The DeepCode framework: the TUI, Desktop, Web and scripts talk to one local service. Highlighted is what DeepCode
> L225: All four share projects, sessions, models, Skills, permissions, Goals and automations.

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/DeepCode 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16861 --> 16959
    line [16869, 16872, 16876, 16878, 16881, 16885, 16889, 16890, 16888, 16889, 16894, 16897, 16912, 16916, 16920, 16923, 16928, 16929, 16935, 16936, 16937, 16938, 16942, 16947, 16949, 16951]
```

2026-11-26 16,869 → 2026-12-25 16,951（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `03e9de3e3d61` · [字段定义](../../DATASET.md)*
