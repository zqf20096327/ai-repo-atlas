# llopresto87/Cypress

⭐ 140 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/llopresto87/Cypress) · 个人维护

**为现有 AI 编码工具安装多角色专家团队与项目知识图谱的种子文件包**

CYPRESS 是一个面向 AI 编码工具的安装器：向仓库复制指令文件、Markdown 方法文档与约二十个仅依赖标准库的 Python 脚本，本身不是库、服务或模型。安装后通过粘贴一段提示词启动会话，读取仓库构建知识图谱（docs/graph/ 下的短链接笔记），后续会话由路由脚本按任务只加载所需笔记以节省上下文；方法要求先写规格再写代码、按任务风险分级（T0-T3）、把需要干净上下文的步骤交给独立 agent。支持 Claude Code、opencode、Prime Agent、Codex CLI 一等接入，GitHub Copilot 为冻结安装。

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

- 路由脚本 graph-lint.py 按任务只加载所需笔记并给出 token 估算
- T0-T3 任务分级，高风险任务全部交给 clean-context specialist agent
- 首次会话构建知识图谱，.cypress/coverage.json 记录覆盖情况，growth-audit.py 审计缺口
- 约二十个脚本仅依赖 Python 标准库

## 适用场景

- 让多个编码会话共享项目记忆而不必每次重读代码
- 给 AI 编码工具建立先规格后代码的工作流程
- 按任务风险决定 AI 流程的繁简程度

## 场景标签

`编码 Agent` `知识图谱` · 领域:编码与开发

## 证据(README 行号)

> L16: CYPRESS is an installer for the AI coding tool you already use. It copies three kinds of file into the repository: 
> L63: It is for developers who work in a code repository through a coding harness. Claude Code, opencode (OpenCode 2), Pr

## 星数曲线

```mermaid
xychart-beta
    title "llopresto87/Cypress 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-18"]
    y-axis "stars" 120 --> 141
    line [121, 123, 128, 129, 130, 131, 132, 133, 134, 139, 140, 140]
```

2026-11-19 121 → 2026-12-18 140（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `94020aa1a835` · [字段定义](../../DATASET.md)*
