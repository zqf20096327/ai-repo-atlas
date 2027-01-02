# Andrea010725/tokendiet

⭐ 148 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Andrea010725/tokendiet) · [官网](https://andrea010725.github.io/tokendiet/) · 个人维护

**为 Python/ML 编码代理提供上下文蒸馏与数值验证门禁的 CLI**

零依赖的 Python 标准库 CLI，配套 Agent Skill（SKILL.md）与可选 PostToolUse 钩子：inspect 命令对日志/CSV 等上下文做无监督聚类蒸馏，gate 命令要求 @contract、@self_consistency、@definition_anchor 三层检查并给出 ACCEPT/FAIL/INSUFFICIENT_EVIDENCE 三值判定；钩子在编辑文件存在同名 .gate.py 时自动执行门禁。含可选 stdio MCP 服务器，README 另给出配对 A/B 实验数据并明确选择性使用建议。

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

- 零依赖、零 LLM 调用、零网络调用的纯标准库 CLI
- 三层正交证据的数值门禁，返回三值判定与 ±6 行崩溃上下文
- Agent Skill 形式随 Claude Code、Codex CLI、Cursor、Antigravity、OpenCode 开箱可用
- 自带配对 A/B 实验结果，指出原生 grep 在代码仓库任务上更省 token

## 适用场景

- 压缩训练日志与脏 CSV 等上下文以减少编码代理的 token 消耗
- 为 ML 数学实现（损失函数、注意力）建立三层数值验证
- 通过 PostToolUse 钩子在代理编辑后自动强制执行门禁
- 为不持 shell 的桌面客户端以 MCP 服务器形式提供同一功能

## 场景标签

 · 领域:开发工具/AI 编码代理基础设施

## 证据(README 行号)

> L8: **Zero-dependency CLI + Agent Skill (`skills.sh`) + Auto-Gate Hook for selective context distillation and three-laye
> L10: *Pure Python 3.9+ standard library (`numpy` optional for `.npz` profiling & numeric checks). Zero LLM calls. Zero n
> L30: Works out of the box with **Claude Code, Codex CLI, Cursor, Antigravity, and OpenCode** (reads `skills/tokendiet/SK

## 星数曲线

```mermaid
xychart-beta
    title "Andrea010725/tokendiet 星数(近 17 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 161
    line [11, 12, 20, 30, 34, 49, 54, 68, 80, 93, 99, 109, 116, 142, 147, 148, 148]
```

2026-12-16 11 → 2027-01-02 148（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a7118eed360d` · [字段定义](../../DATASET.md)*
