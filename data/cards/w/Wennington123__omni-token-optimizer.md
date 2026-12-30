# Wennington123/omni-token-optimizer

⭐ 21 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Wennington123/omni-token-optimizer) · 个人维护

**面向 coding agent 的本地缓存感知 token 优化套件**

为 OpenCode v2 编码 agent 提供的 token 与成本优化套件：通过 ingestion gate 在工具输出进入上下文前做确定性裁剪、prefix discipline 保持缓存前缀不被破坏，并提供可选的 break-later 批量省略（按缓存价与 fresh 价的 break-even 公式决定是否裁剪历史）。本地运行、无遥测无网络调用，harness 本地输出成本与 token 统计。提供 shell 一键安装脚本与 git clone 手动安装，支持 compat/safe/auto 三种模式，需 python3 供安装器写 OpenCode 配置。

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

## 能力要点

- 工具输出进入上下文前的确定性裁剪（per-tool trimmer、ANSI 清理、重复行折叠）
- 基于价格快照的模型感知 break-even 计算（R* 公式），auto 模式仅在收益成立时批量裁剪
- 本地运行、无遥测无网络调用，统计仅存内存，stash 可选且 0600 权限
- 提供 compat 模式完整复现 v2 行为及 --rollback 回滚

## 适用场景

- 长会话编码 agent 的上下文与缓存读取成本优化
- 控制工具输出占用 context window 的体积
- 本地核算 agent 会话的 token 花费

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Cache-aware token optimization for coding agents.** v3 is built around one measured fact:
> L194: The installer copies the skill, subskills, hooks and (when `~/.config/opencode` exists) the
> L225: Tested with OpenCode v2.6.x.

## 星数曲线

```mermaid
xychart-beta
    title "Wennington123/omni-token-optimizer 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-30"]
    y-axis "stars" 14 --> 22
    line [15, 17, 18, 19, 20, 21, 21]
```

2026-12-01 15 → 2026-12-30 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3555a89c01e1` · [字段定义](../../DATASET.md)*
