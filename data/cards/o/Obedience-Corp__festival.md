# Obedience-Corp/festival

⭐ 221 · Shell · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Obedience-Corp/festival) · [官网](https://fest.build) · 组织维护 · 中文 README

**让开发者以模板与流程管理编码 agent 的工作框架**

Festival 是一套围绕编码 agent 的工程化流程工具，包含三个组件：Fest 负责长期目标拆解为阶段与任务并跟踪执行，Camp 管理跨会话共享的项目上下文，Obey 以本地守护进程启动和监督 agent 会话（另提供 ob CLI）。计划、决策、进度与验证记录均保存在文件与 Git 中，可跨会话续接。通过 Homebrew/npm/Scoop 安装，需 Git；Festival App 为可选桌面终端，许可条款单独说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fest/Camp/Obey 三组件：规划、共享上下文与后台编排
- 计划、决策、进度与检查记录存于文件和 Git，可跨会话续接
- fest next 循环驱动规划-执行-审查-交接的可重复流程
- fest watch 进度视图与 fest gif 生成可分享的重放 GIF

## 适用场景

- 把跨仓库的大功能拆成阶段任务交给编码 agent 执行并留存审查证据
- 让多个 agent 会话在同一项目的共享上下文中续接工作
- 定期审查依赖变更并生成待批准的更新清单

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Festival gives you the tools to build that process through **templates and
> L121: |Obey|**Oversight and background orchestration.** Runs a local daemon that tracks agent sessions, launches and sup
> L129: commands, including Claude Code, Codex, Grok Build, Cursor, or OpenCode. Add Obey

## 星数曲线

```mermaid
xychart-beta
    title "Obedience-Corp/festival 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 181 --> 223
    line [184, 185, 186, 191, 192, 193, 197, 198, 199, 200, 201, 205, 216, 218, 219, 220, 220]
```

2026-12-04 184 → 2027-01-02 220（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `26333c790e92` · [字段定义](../../DATASET.md)*
