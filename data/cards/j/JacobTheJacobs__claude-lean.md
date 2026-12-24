# JacobTheJacobs/claude-lean

⭐ 506 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JacobTheJacobs/claude-lean) · [官网](https://www.npmjs.com/package/claude-lean) · 个人维护

**为 Claude Code 用户降低 token 与编码成本的优化插件**

Claude Code 的优化插件：通过关闭 next-prompt 建议、自动会话标题、idle recap 等后台请求，移除低频工具条目、缩短重复的 skill 描述并避免 prompt-cache 失效，降低 token 消耗。不改行为指令，安装时备份现有配置，支持一键卸载，并附 doctor 检查与基于本地日志的费用报告。附 SWE-bench/THOL 基准数据，作者注明结果随工作负载与版本变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 npx 命令安装，可逆卸载，安装时备份配置
- 减少后台请求与重复 prompt 开销，避免缓存失效
- doctor 检查与基于本地日志的用量费用报告
- 附带 SWE-bench（33 任务）与 THOL 基准测量数据

## 适用场景

- 降低 Claude Code 日常编码的 token 账单
- 排查 Claude Code 隐藏后台请求的开销来源
- 在不改变编码工作流的前提下压缩上下文占用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Claude Lean is a free, open-source Claude Code optimizer** that helps reduce this hidden overhead while keeping yo
> L25: Claude Lean reduces background requests, removes a rarely used tool entry, shortens repeated skill descriptions, an

## 星数曲线

```mermaid
xychart-beta
    title "JacobTheJacobs/claude-lean 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-24"]
    y-axis "stars" 0 --> 555
    line [9, 11, 12, 13, 506]
```

2026-12-13 9 → 2026-12-24 506（+497）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2a805e69b71a` · [字段定义](../../DATASET.md)*
