# uttam-gelot/payo

⭐ 46 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/uttam-gelot/payo) · [官网](https://payo.uttamgelot.com/) · 个人维护

**访谈式 CLI：为项目生成 AGENTS.md 与 agent 技能文件及强制钩子**

交互式 CLI 工具，通过问答访谈了解项目的技术栈、目录约定、测试与提交规范，生成 AI 编码助手读取的 AGENTS.md 入口与 .agents/skills/ 下的 SKILL.md 技能文件；支持读取 package.json、pyproject.toml 等清单自动检测 8 种语言的既有项目，并可解析本地 git 历史推断分支与提交规范。在有 agent CLI（claude/codex/cursor-agent 等）时驱动其生成内容，否则回退模板。可同时写入 git hook 与工具原生 pre-tool 门禁强制执行规范，全部数据本地处理、无后端与遥测。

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

- 访谈生成按需裁剪的技能文件（200+ 问题库、100+ 技术模块）
- git hook 与 agent pre-tool 门禁双层强制规范，不止于建议
- 从清单与本地 git 历史自动检测既有项目栈（历史不进入 AI 提示）
- 单一通用布局，通过 symlink 让多工具读取同一份 SKILL.md

## 适用场景

- 新仓库从第一次提交就让 AI 助手遵循团队约定
- 团队成员在不同 AI 工具间切换时保持同一套项目规范
- 为已有仓库生成贴合实际栈与提交习惯的规则文件

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L20: AI coding assistants are only as good as the context they're given. Payo is an
> L78: It runs the agent CLI you already have installed and authenticated — `claude`,

## 星数曲线

```mermaid
xychart-beta
    title "uttam-gelot/payo 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2027-01-01"]
    y-axis "stars" 35 --> 47
    line [36, 37, 40, 39, 42, 45, 46, 46]
```

2026-12-03 36 → 2027-01-01 46（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f6b6b9f73a13` · [字段定义](../../DATASET.md)*
