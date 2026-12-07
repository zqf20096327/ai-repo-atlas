# JuliusBrussee/caveman

⭐ 125,243 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/JuliusBrussee/caveman) · [官网](https://docs.caveman.so/caveman) · 个人维护

**给编程 agent 减少读写 token 的技能与本地代理**

由 Skill 与本地代理两部分组成：Skill 规定 agent 回答采用固定结构的短句风格（基于 ASD-STE100 受控英语），代码、命令、路径等 payload 保持逐字不变；代理在模型读取前压缩日志、代码、diff、JSON/CSV 等工具输出，压缩结果先存本地磁盘，原始内容可恢复。另有自动选择模型与 effort、脚本复用（Blocks）、token 消耗分析等模块，每个模块可独立开关。提供 npm 安装器与 Windows PowerShell 脚本，声明支持 30+ 编程 agent，需要 Node.js 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 51,90 位贡献者
- 涨星:近 1 天 **+418**(自 20261016 起算)
- 安装:npm 包 `@caveman-ai/cli@latest` 月下载无数据
- 平台:WINDOWS / LINUX · 协议:MCP

## 能力要点

- Say less：固定结构短句规则，代码与命令逐字保留
- Read less：trim-2 本地模型按提问筛选工具输出的相关行，输出前先落盘可恢复
- Auto：按提问选择模型与 effort；Blocks：保留并复用 agent 写的脚本
- 各功能独立开关，caveman status/off 控制

## 适用场景

- 降低 Claude Code 等 agent 的会话 token 费用
- 减少 agent 读取日志和大型文档时的输入量
- 为多个编程 agent 统一安装同一套输出压缩规则

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Caveman make your AI agent say less and read less. Code stay exact. Brain still big.**
> L62: After that, plain `claude` stays caveman'd. So do Codex, Gemini CLI, OpenCode, and 30+ more. It runs on your machin
> L73: |**Read less**|Logs, code, diffs, JSON, CSV, docs, and test output shrink before the model reads them. `trim-2` kee

## 星数曲线

```mermaid
xychart-beta
    title "JuliusBrussee/caveman 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 113728 --> 126289
    line [114774, 118315, 118865, 119108, 119399, 119677, 119956, 120420, 120749, 121046, 121291, 121538, 121774, 121960, 122155, 122421, 122842, 123076, 123311, 123493, 123696, 124028, 124358, 124630, 124894, 125065, 125243]
```

2026-11-07 114,774 → 2026-12-07 125,243（+10,469）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ce52bbd53f54` · [字段定义](../../DATASET.md)*
