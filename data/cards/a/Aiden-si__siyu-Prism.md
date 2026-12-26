# Aiden-si/siyu-Prism

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Aiden-si/siyu-Prism) · 个人维护 · 中文 README

**给 AI 编程 Agent 用的本地多 CLI 统一调度器**

以 Skill 形式部署的本地调度脚本：通过 Python 入口 delegate.py 将任务分派给本机已安装的 7 种 AI 编程 CLI（Claude Code、Codex、Antigravity、WorkBuddy、DeepSeek Harness、Grok Build、GitHub Copilot CLI），区分只读/写模式并调用各 CLI 原生权限机制，执行前后抓取 git 状态做变更审计，仅在任务成功后执行 --verify 验证命令。面向使用支持 Skill 的 AI Agent 的开发者；限制：需 Python 3.10+ 与至少一个已认证 CLI，write 模式会传入最高权限参数，权限约束为提示词级加事后审计，非系统级隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一入口调度 7 种本地 AI 编程 CLI，支持别名调用
- Read/Write 模式配合 --allow-path/--forbid-path 与事后 Git 审计
- Session 绑定与防伪恢复（sha256 索引 session_id/runner/workspace）
- 结果输出结构化 JSON 契约与 Markdown 副本

## 适用场景

- 让一个 CLI 写的代码交给另一个 CLI 交叉审查
- 批量给不同本地 Agent 分派任务并统一收集结果
- 对 Agent 的文件改动做执行前后 Git 对比审计

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: 面向 AI Agent Skill 的本地多 CLI 统一调度器：**一个入口，多个 Agent，统一调度，真实验证。**
> L21: - **四层轻量架构**：Skill 入口层（`SKILL.md`）→ 任务调度层（`delegate.py` + `core/`）→ Runner 适配层（`runners/`）→ 执行与验证层（`execution/` + `

## 星数曲线

```mermaid
xychart-beta
    title "Aiden-si/siyu-Prism 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-24 8 → 2026-12-26 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `47539f53a359` · [字段定义](../../DATASET.md)*
