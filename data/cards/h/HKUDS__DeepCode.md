# HKUDS/DeepCode

⭐ 16,952 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/HKUDS/DeepCode) · [官网](http://arxiv.org/abs/2512.07921) · 组织维护 · 中文 README

**开源编码 Agent：编辑代码、运行测试并恢复中断任务**

面向开发者的开源编码 Agent，提供 TUI、Web、Desktop 与脚本四种客户端，共享同一个本地后台服务。核心机制包括 Goal 持久化（跨客户端保留任务、跨重启恢复）、执行后验证（运行用户确认的检查并将失败回传重试）、可选独立审查者、上下文压缩时保留用户指令、时间/token 预算与停滞自动停止。支持 Skills、MCP 工具、命令沙箱（Linux 需 bubblewrap）与工具权限审批。Python 3.12+，通过 uv 安装。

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

- Goal 机制：持久任务、确认检查、独立审查与自动停止
- TUI/Web/Desktop/CLI 四客户端共享一个本地后台服务
- 支持 Skills 运行时、MCP 工具目录与指纹校验
- 多模型接入：OpenRouter 模板、本地模型及其他 provider

## 适用场景

- 让 Agent 按规范修改模块并为每条规则补测试
- 终端发起任务，在浏览器中审查 diff 与测试结果
- 通过 Skills 与 MCP 扩展 Agent 能力并管控工具权限

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: An open-source coding agent that edits code, runs tests and resumes interrupted tasks.
> L169:  The DeepCode framework: the TUI, Desktop, Web and scripts talk to one local service. Highlighted is what DeepCode
> L173: |**Deep Context**|Reads project structure, instructions, Skills, session history and memory.|

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/DeepCode 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16865 --> 16958
    line [16872, 16876, 16878, 16881, 16885, 16889, 16890, 16888, 16889, 16894, 16897, 16912, 16916, 16920, 16923, 16928, 16929, 16935, 16936, 16937, 16938, 16942, 16947, 16949, 16951, 16951]
```

2026-11-27 16,872 → 2026-12-26 16,951（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9047adbbf4e5` · [字段定义](../../DATASET.md)*
