# SatyamSingh-Git/ElevenPowers

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/SatyamSingh-Git/ElevenPowers) · [官网](https://satyamsingh-git.github.io/ElevenPowers/architecture/) · 个人维护

**编码代理完成度证据核验运行时：判定工作何时真正完成**

面向编码代理的证据与验证层：监听代理已运行的命令（测试、类型检查、构建），把输出转化为带文件指纹的证据记录，据此计算 VERIFIED/UNVERIFIED/STALE/CONTRADICTED 四态完成度；编辑被观测文件后证据转为 STALE，如同 make 使目标文件失效。提供影响分析（ImpactGraph）、TestMiner、变异测试强度检查、证据报告导出（Markdown/JSON），并支持五种主机集成。README 称其为报告而非阻断工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 把命令输出转化为绑定文件指纹的证据记录，证据随代码编辑失效（STALE）
- 从证据计算完成状态，四态：VERIFIED/UNVERIFIED/STALE/CONTRADICTED
- 五种主机集成：Claude Code、Codex、Gemini CLI、Cursor Agent、GitHub Copilot CLI
- TestMiner 与变异测试检查测试的判别力，标记无判别信息的检查

## 适用场景

- 核验编码代理声称“已完成”的修复是否有测试证据支撑
- 代码后续编辑后追踪哪些验证证据已过期需重跑
- 评估现有测试能否区分真实改动与极端值替换

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L16: > **What this is.** An evidence and verification layer for coding agents, with change-impact analysis and project h
> L17: > It watches the commands your agent already runs, turns their output into **evidence**, and binds each record to t
> L31: 9. **Five host integrations:** Claude Code, Codex, Gemini CLI, Cursor Agent and GitHub Copilot CLI.

## 星数曲线

```mermaid
xychart-beta
    title "SatyamSingh-Git/ElevenPowers 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [17, 19, 19]
```

2026-11-27 17 → 2026-12-26 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fecf1e887e17` · [字段定义](../../DATASET.md)*
