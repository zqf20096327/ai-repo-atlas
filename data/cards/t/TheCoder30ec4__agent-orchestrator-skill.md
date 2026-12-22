# TheCoder30ec4/agent-orchestrator-skill

⭐ 3 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/TheCoder30ec4/agent-orchestrator-skill) · 个人维护

**让 Claude Code 按任务动态组建子代理团队并并行执行的插件**

以 Claude Code 插件形式提供，将主会话变为多代理编排器：按任务规模决定直做、单专家或团队，运行时生成原生 .claude/agents/*.md 代理定义，规划带依赖图与并行波次的执行计划，通过 PreToolUse hook 强制文件所有权边界，维护可恢复的持久状态并验证每个交付物。提供 dev 与 everyday 两个变体，分别面向技术用户的软件项目与非技术用户的文档/研究任务。每次运行有截止时间与预算约束，附 HTML 仪表盘展示进度与 token 用量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务动态生成子代理定义，无固定团队，可发明新角色
- 并行波次执行计划与文件所有权 glob 边界强制
- 任务验证（verify 命令）失败即拒绝标记 done，状态可恢复
- Plan Mode 下通过 UserPromptSubmit hook 自动激活

## 适用场景

- 让 Claude Code 端到端完成带 git/PR/审查的软件项目
- 非技术用户用普通语言生成演示文稿、HTML 页面与研究报告
- 多任务并行开发时防止代理越界修改他人文件
- 长时间任务中断后从持久状态恢复继续执行

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Claude Code plugin that turns Claude into a multi-agent orchestrator. You describe a task. Claude sizes the work, 
> L87: |**Scripts** (`orch.py`)|Deterministic work only: validation, file generation, registry, DAG maths, state, reports|
> L180: - Claude Code (tested on 2.1.316 and 2.1.322)

## 星数曲线

```mermaid
xychart-beta
    title "TheCoder30ec4/agent-orchestrator-skill 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c3c2009bf545` · [字段定义](../../DATASET.md)*
