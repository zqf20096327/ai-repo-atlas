# rtk-ai/rtk

⭐ 92,116 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rtk-ai/rtk) · [官网](https://www.rtk-ai.app) · 组织维护

**为 AI 编码 agent 压缩命令输出、降低 token 消耗的 CLI 代理**

以单个 Rust 二进制形式提供的命令行代理：hook 拦截 shell 命令，将 git、cargo、npm、pytest、docker、kubectl 等 100+ 命令的输出在 agent 读取前压缩（每条命令 25 ms 以内），`rtk gain` 在本地统计节省量。可选的 pipeline 文件扩展压缩范围到工具调用与 API 流量，并可把大文件读取转交给用户自选的较便宜模型；`rtk-proxy` 守护进程（BUSL-1.1 单独许可）处理 provider API 流量。RTK Pro 为企业版，提供网关、成本控制、密钥脱敏与策略拦截，20 人以下团队免费。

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

- 维护:`active` — 距上次 push 0.8 天,年发版 100,172 位贡献者
- 涨星:近 1 天 **+159**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 压缩 100+ 常用开发命令的输出，每条命令 25 ms 以内
- 过滤失败时输出原始结果并透传退出码，不阻塞流程
- pipeline 机制：一个文件扩展到工具调用、API 流量与大文件转交
- `rtk gain` 本地统计节省的 token 与历史

## 适用场景

- 给 Claude Code 等 agent 挂 hook，减少读取命令输出消耗的 token
- 团队统一管理 agent 的成本预算与危险命令策略
- 通过代理把大文件读取转交给更便宜的模型

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L3:  The cost reduction engine for AI coding agents.
> L35: Test runs, diffs, logs and builds are compressed before your agent reads them. 100+ commands, under 25 ms per comma
> L74: Restart your agent. That's it: when it runs `git status`, RTK runs `rtk git status` and the agent reads a 3-line su

## 星数曲线

```mermaid
xychart-beta
    title "rtk-ai/rtk 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 88335 --> 92325
    line [88667, 88803, 88881, 88969, 89071, 89327, 89466, 89608, 89720, 89806, 89932, 90033, 90186, 90285, 90388, 90480, 90626, 90786, 90924, 91052, 91153, 91245, 91357, 91695, 91881, 91993, 91993]
```

2026-12-04 88,667 → 2027-01-02 91,993（+3,326）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `4c597e90fb8f` · [字段定义](../../DATASET.md)*
