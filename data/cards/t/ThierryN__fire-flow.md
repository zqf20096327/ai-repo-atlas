# ThierryN/fire-flow

⭐ 79 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/ThierryN/fire-flow) · 个人维护

**给 Claude Code 用户的结构化工作流编排插件**

面向 Claude Code 用户的插件，提供 Plan→Execute→Verify→Handoff 的编号流水线（51 个斜杠命令，8 个层级）、跨会话会话记忆、并行任务执行、每阶段质量门验证（70 分制）以及可复用的模式技能库（118+ 模式，涵盖认证/API/支付等）。通过 Qdrant 向量数据库（经 Docker 运行、经 MCP 接入）实现持久记忆，可选 Ollama 本地嵌入；支持 /fire-autonomous 自动驾驶模式、Playwright E2E 测试与安全扫描。前置要求为已安装 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 个斜杠命令覆盖核心流程、自治、调试、验证等 8 个层级
- 基于 Qdrant + MCP 的跨会话持久记忆，可选 Ollama 本地嵌入
- 70 分制质量门与 Playwright E2E 自动验证
- 技能库自动抽取模式并通过 /fire-add-new-skill 保存

## 适用场景

- 在 Claude Code 上进行多阶段复杂项目开发，避免会话间丢失上下文
- 让 Claude 自动计划、编码并验证整个项目阶段
- 积累团队可复用的编码模式与技能库
- 对生成的代码做质量验证与安全扫描

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Dominion Flow gives Claude a complete, structured way to take your project from idea to finished code — with built-i
> L36: Are you using Claude Code to build projects but feeling limited by session-hopping, lack of structure, or the need 
> L57: Dominion Flow is designed to be easily installed as a Claude Code plugin. Simply clone the repository and run the i

## 星数曲线

```mermaid
xychart-beta
    title "ThierryN/fire-flow 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-12-02 78 → 2026-12-31 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c95b20ecfa87` · [字段定义](../../DATASET.md)*
