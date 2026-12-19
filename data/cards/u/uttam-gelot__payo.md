# uttam-gelot/payo

⭐ 46 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/uttam-gelot/payo) · [官网](https://payo.uttamgelot.com/) · 个人维护

**面向 AI 编码工具用户：访谈后生成项目规则文件与执行钩子**

Payo 是一个交互式 CLI：通过访谈了解项目的语言、框架、数据库、测试与约定，生成 AGENTS.md 入口与 .agents/skills/ 下的技能文件，并提供 git hook 与 Claude/Cursor/Copilot/Codex/Antigravity 的 pre-tool 门禁来强制执行这些规则。有已装 agent CLI 时驱动其 AI 生成项目专属内容，否则回退模板；从清单读取栈信息、解析本地 git 历史推断约定；200+ 问题覆盖 100+ 技术模块；无后端、无账号、无遥测，本地运行。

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

- 访谈后生成 AGENTS.md 与统一布局的技能文件，多工具共用单一 SKILL.md（symlink 指向）
- git hook 与 agent pre-tool 门禁双层强制执行规则
- 从 manifests 与本地 git 历史检测栈与约定，检测不到则跳过而非填默认值
- 可重复运行：增量更新、中断恢复、无遥测

## 适用场景

- 新仓库从第一次提交就让 AI 助手遵循团队约定
- 团队成员的多个 AI 工具读取同一份项目规则
- 在既有仓库自动检测技术栈并生成对应指导文件
- 用 git hook 硬性拦截违反约定的提交或推送

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L20: AI coding assistants are only as good as the context they're given. Payo is an
> L25: It supports **Claude, Cursor, GitHub Copilot, Codex, Windsurf, Zed, and
> L43: The fix is the guidance files agents read — an `AGENTS.md` entrypoint plus

## 星数曲线

```mermaid
xychart-beta
    title "uttam-gelot/payo 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-19"]
    y-axis "stars" 29 --> 47
    line [30, 34, 36, 37, 40, 39, 42, 45, 46, 46]
```

2026-11-20 30 → 2026-12-19 46（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `22acf20ca7d9` · [字段定义](../../DATASET.md)*
