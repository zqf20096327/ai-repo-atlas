# uttam-gelot/payo

⭐ 46 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/uttam-gelot/payo) · [官网](https://payo.uttamgelot.com/) · 个人维护

**通过访谈为项目生成 AGENTS.md 与 agent skills 并加钩子强制的 CLI**

Payo 是一个交互式 CLI：先向开发者询问项目的技术栈（语言、框架、数据库、认证、测试、规范），再生成 AI 编码助手读取的引导文件——AGENTS.md 入口加 .agents/skills/ 下的 SKILL.md。若检测到已安装的 agent CLI（claude/codex/cursor-agent/copilot/agy），则驱动其 AI 生成项目专属内容，否则回退到模板。可解析本地 git 历史推断分支与提交规范，并可选生成 git hook 与 pre-tool 门禁强制执行规则。支持 Claude Code、Cursor、Copilot、Codex、Windsurf、Zed、Antigravity。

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

- 200+ 面向技术栈的问题、100+ 技术模块的适应性访谈
- 通用技能布局：每个主题一个 SKILL.md，Claude Code 与 Windsurf 通过 symlink 指向
- 生成 git hook 与原生 pre-tool 门禁，硬阻断违反规则的提交/推送
- 读取 package.json/pyproject.toml/Cargo.toml 等清单自动检测栈并预填问卷

## 适用场景

- 新仓库开工时让 AI 助手从第一次提交就遵循团队规范
- 团队统一各成员助手遵循相同的目录、命名、测试与 git 规则
- 在 Claude、Cursor、Copilot 之间切换时共用同一份项目引导文件
- 引导尚未搭建的技术栈并生成可运行项目脚手架提示

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L20: AI coding assistants are only as good as the context they're given. Payo is an
> L43: The fix is the guidance files agents read — an `AGENTS.md` entrypoint plus
> L78: It runs the agent CLI you already have installed and authenticated — `claude`,

## 星数曲线

```mermaid
xychart-beta
    title "uttam-gelot/payo 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-23", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16"]
    y-axis "stars" 29 --> 47
    line [30, 34, 36, 37, 40, 39, 42, 45, 46, 46]
```

2026-11-17 30 → 2026-12-16 46（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2d755bafed1f` · [字段定义](../../DATASET.md)*
