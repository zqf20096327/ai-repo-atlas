# Saifi-DEV-Ux/arcwright

⭐ 8 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Saifi-DEV-Ux/arcwright) · 个人维护

**以 Claude 为架构师、调度本地/云模型 agent 团队写代码的编排工具**

Arcwright 是 Claude Code 的插件，把 Claude 设为项目架构师：由 Claude 拆解任务、写规格、为每个任务指派带角色和模型的 agent（Google Antigravity 或本地模型服务器），并在完成后审查变更、回传修复直至通过。提供实时控制台与交互地图展示各 agent 状态，支持配额限流时的模型切换、git 检查点回滚、按模型历史表现学习路由，以及限制在项目目录内的沙箱。依赖 Node 18+ 与 Claude Code，本地与 Antigravity 代理二者至少其一。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行编排：每任务独立角色与模型，Claude 自动选型并说明理由
- 自动发现本地模型服务器（Ollama/LM Studio/llama.cpp/vLLM/Jan 等 8 类端口）
- 审查回路：任务完成即跑测试，失败回传同一 agent 会话继续修复
- git 检查点与一键回滚，模型限流时自动换手并保留已完成工作

## 适用场景

- 让 Claude 规划功能并由多个 agent 并行实现
- 在本地模型上零成本跑小任务且代码不出机器
- 限制 agent 只能使用我指定的模型（如仅本地）

## 场景标签

`多智能体` `编码 Agent` `代码审查` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L5: Arcwright turns Claude Code into the architect of your project and a team of AI agents into its builders. Claude pla
> L29: - **Everything on disk, zero dependencies.** Specs, reports, logs and the live timeline live in `.bridge/`. Node 18
> L141: ## Local agents (experimental)

## 星数曲线

```mermaid
xychart-beta
    title "Saifi-DEV-Ux/arcwright 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-02 6 → 2026-12-11 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `58d87fea885c` · [字段定义](../../DATASET.md)*
