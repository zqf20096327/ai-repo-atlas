# sangrokjung/claude-forge

⭐ 912 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sangrokjung/claude-forge) · [官网](https://sangrokjung.github.io/claude-forge) · 个人维护

**为 Claude Code 终端助手加装 agents/commands/skills/hooks 配置包**

面向终端中运行 Claude Code 的开发者的配置扩展包，一次安装提供 16 个专业 agent、35 个斜杠命令、33 个 skills、22 个 hooks（覆盖 21 个生命周期事件）、14 个规则文件与 4 个 MCP 连接。机制上通过 hooks 在 Claude 每次操作前后执行安全检查（拦截危险命令/泄密），v4.0 引入 maker≠checker 的对抗验证循环：由未见过编写者推理的独立 agent 审查变更并返回 APPROVE/REQUEST_CHANGES/UNVERIFIED。安装时可能覆盖同名已有配置文件，README 要求先备份 ~/.claude。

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

- 16 个专业 agent（planner、security-reviewer、adversarial-reviewer 等）
- 22 个 hooks 提供后台安全检查，覆盖 21 个生命周期事件
- v4.0 对抗验证循环：独立 agent 在未见推理的前提下审查变更
- 提供插件安装（部分功能）与 install.sh 完整安装两种方式

## 适用场景

- 给 Claude Code 一键配置测试/安全/审查工作流
- 在后台自动拦截危险命令与密钥泄露
- 让独立 agent 对代码变更做对抗式复核

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10:  oh-my-zsh for Claude Code — one install, full professional kit
> L44: Claude Forge is the **equipment pack** for that assistant. One install gives it:
> L49: - 22 safety checks (hooks) that run silently in the background every time it touches your code — including an unatt

## 星数曲线

```mermaid
xychart-beta
    title "sangrokjung/claude-forge 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2027-01-01"]
    y-axis "stars" 886 --> 914
    line [888, 890, 891, 893, 896, 898, 903, 905, 907, 908, 910, 906, 908, 909, 910, 911, 912, 912]
```

2026-12-03 888 → 2027-01-01 912（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6bce04c06bac` · [字段定义](../../DATASET.md)*
