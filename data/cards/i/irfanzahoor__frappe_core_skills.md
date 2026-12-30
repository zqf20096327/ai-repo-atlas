# irfanzahoor/frappe_core_skills

⭐ 14 · MIT · 推送 2026-11-27 · [GitHub](https://github.com/irfanzahoor/frappe_core_skills) · 个人维护

**为 Claude Code 提供 Frappe/ERPNext v14–v16 编码规则的技能包**

将 Frappe 代码规范与技能包内容重组为 23 个按任务分支加载的 Markdown 技能，覆盖核心编码、代码审查（79 条确定性检查）、Server Scripts、报表、性能、升级、调试、测试、运维、权限、集成等场景。通过 Claude Code 插件市场或手动复制到 skills 目录安装，附带 4 个 agent 与 3 个斜杠命令；技能为纯 Markdown，不执行脚本、无网络调用。Agents 与命令仅限 Claude Code，其他 AI 助手仅能以规则文件方式使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 23 个分支化技能，会话启动仅加载 23 条单行描述，任务触发时才加载正文
- frappe-code-review 提供 79 条确定性检查（FR-001–FR-082）
- 附带 4 个 agent（reviewer/migrator/builder/doctor）与 3 个命令
- 兼容 v14/v15/v16 版本差异表，纯 Markdown 无脚本无网络调用

## 适用场景

- 让 Claude Code 按 Frappe 框架规范编写和审查代码
- 规划 v14→v15→v16 升级并扫描已移除的 API
- 为 Frappe 项目配置 CLAUDE.md 约束助手可编辑的 DocType 范围

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: split into focused **branches**. Each task loads only its own branch.
> L157: The skills are plain Markdown. They run no scripts, make no network calls and collect no data.

## 星数曲线

```mermaid
xychart-beta
    title "irfanzahoor/frappe_core_skills 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-28", "2026-12-30"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-30 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e1619a1eaf54` · [字段定义](../../DATASET.md)*
