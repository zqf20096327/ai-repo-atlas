# microsoft/ArgusAgent

⭐ 162 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/microsoft/ArgusAgent) · [官网](https://argusbot.cn) · 组织维护 · 中文 README

**多智能体编排运行时：调度编码 CLI 长时执行研究工程任务**

TypeScript 编写的多智能体运行时，将任务拆分给 Manager、Planner、Engineer、Reviewer 四种角色，每轮调用用户已安装的编码代理 CLI（Codex/Claude Code/Copilot CLI/Pi）执行工作；角色间通过'信件'交接，Reviewer 独立复检结果。提供 Web 界面、技能库与社区技能包安装、bubblewrap 沙箱隔离、systemd/launchd 常驻服务与桌面应用。需要 Node.js 22.12+ 与至少一个已登录的后端 CLI；npm 包尚未发布，当前需从开发预览仓库源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Manager/Planner/Engineer/Reviewer 四角色分工，信件式任务交接与留痕
- 复用已有编码代理 CLI 作为后端，无自有账号体系
- Linux 下 bubblewrap 沙箱：系统目录只读、项目目录按角色限权
- 技能库与社区技能包的安装/卸载管理

## 适用场景

- 让多角色代理团队长时间执行软件工程任务
- 代理执行研究与工程工作时保留人工决策节点
- 通过 Web 页面跟踪项目进度、信件时间线与产出文件

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L36: **Argus takes the Driver's seat** and splits it across four roles. Every turn a role takes
> L37: is a call to a coding-agent CLI you already use; Argus hands the work from role to role,
> L83: **Backends:** `OpenAI Codex CLI` · `Claude Code` · `GitHub Copilot CLI` · `Pi`

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/ArgusAgent 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 150 --> 163
    line [151, 152, 153, 154, 155, 157, 158, 160, 161, 162, 162]
```

2026-11-24 151 → 2026-12-23 162（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `546d3db8756e` · [字段定义](../../DATASET.md)*
