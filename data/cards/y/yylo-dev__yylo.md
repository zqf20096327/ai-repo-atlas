# yylo-dev/yylo

⭐ 69 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/yylo-dev/yylo) · [官网](https://yylo.dev) · 组织维护

**多后端 coding-agent 编排 CLI：统一接入并自动化编码代理**

一个 Node.js CLI（npm 包 @yylo/cli，命令 yylo/yy），让开发者在终端或浏览器中运行多种官方 coding-agent 后端（Pi、Antigravity、Claude Code、Codex），使用各自的官方 CLI 与用户自己的订阅账号鉴权。提供 Workflows 循环与 YAML 工作流、YYLO Web 本地 Web UI、YYLO Ledger（Git 原生的任务/知识存储）、模型快捷别名、简单与高级两种工作区模式（高级模式用隔离 worktree 与 Git 合并）。运行需 Node.js 20.10+、npm、Git，且需自行安装所选后端官方工具。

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

- 统一 CLI/Web 界面切换 Pi、Antigravity、Claude Code、Codex 四种后端
- YAML 工作流与多步循环编排，支持迭代上限与循环元数据变量
- YYLO Ledger：Git 原生的任务/工作流/artifact 存储，提示词可用 ##ID 引用记录自动注入上下文
- 高级工作区模式：元数据控制器与隔离任务 worktree、确定性 Git 合并

## 适用场景

- 在同一界面下切换使用多个编码代理后端而不绑定单一厂商
- 用 YAML 工作流串联代理步骤与测试命令做可重复的自动化任务
- 把任务、规格与会话记录保存在自己拥有的 Git 仓库中

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An open-source Agent Harness with your choice of official coding-agent backends — without vendor lock-in.**
> L5: YYLO lets you run coding agents from the terminal or browser using **Pi**, **Antigravity**, **Claude Code**, or **Co
> L64: YYLO delegates execution to each provider's official backend CLI/runtime. Install and sign in with the official too

## 星数曲线

```mermaid
xychart-beta
    title "yylo-dev/yylo 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 68 --> 70
    line [69, 69]
```

2026-11-20 69 → 2026-12-19 69（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f6f002813386` · [字段定义](../../DATASET.md)*
