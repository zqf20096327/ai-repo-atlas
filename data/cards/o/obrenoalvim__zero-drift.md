# obrenoalvim/zero-drift

⭐ 35 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/obrenoalvim/zero-drift) · [官网](https://github.com/obrenoalvim/zero-drift) · 个人维护

**给 Claude Code 长会话防跑偏的技能插件：跨会话延续任务**

以 Claude Code 插件形式安装的 skill，通过两条规则维持长会话质量：每条回复以用户名字开头（作为会话退化的信号），以及维护项目根目录的 TASK.md 任务文档，要求 AI 以命令输出和退出码作为证据记录工作，未证实的进展写入 Unverified/Pending。SessionStart hook 在每个新会话注入规则；上下文填满后新会话通过读取 TASK.md 续接。需要 Node.js；对 Cursor/Copilot 等仅支持手动方式使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SessionStart hook 在每个新会话自动注入规则
- 回复以用户名字开头作为会话漂移信号
- TASK.md 要求命令输出/退出码作为证据，未证实工作写入 Unverified/Pending
- 无网络调用，hook 仅读取本地文件

## 适用场景

- 长时间编码任务中在新窗口无缝续接上下文
- 检测 AI 会话退化并在跑偏前切换新会话
- 在 Cursor/Copilot 中通过规则文件使用相同约定

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: Zero Drift is a Claude Code skill with two rules, applied from the first response to the last. Install it as a plug
> L69: 1. A `SessionStart` hook (`hooks/inject.js`) reads `skills/zero-drift/SKILL.md` and adds it to the context of each 
> L86: **Requirement:** Node.js on your `PATH`. The hook runs `node hooks/inject.js`.

## 星数曲线

```mermaid
xychart-beta
    title "obrenoalvim/zero-drift 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [36, 35, 35]
```

2026-12-04 36 → 2027-01-02 35（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cdc9d460cc7b` · [字段定义](../../DATASET.md)*
