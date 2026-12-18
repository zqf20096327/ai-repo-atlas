# darkroomengineering/engine

⭐ 58 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/darkroomengineering/engine) · 组织维护

**为 Claude Code/Codex 等编码代理安装团队标准与工作流配置**

Engine 是 Darkroom Engineering 团队的编码代理配置包：通过安装器向 Claude Code、Codex CLI 与 Google Antigravity 写入用户级配置，注入 skills、agents、hooks 与设置，同时保留个人配置。提供 /fix、/build、/dr-review、/proof-of-work、/land、/handoff 等工作流，按文件跨度与安全敏感度将任务分派给后台子代理，支持会话交接、进度回写 GitHub issue、/harvest 将会话沉淀为技能、/rollback 回滚安装。支持 npx、curl 脚本与 PowerShell 三种安装方式。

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

- 一个安装器为 Claude Code、Codex、Antigravity 三种代理注入团队配置并保留个人设置
- 技能化工作流：/fix、/build、/dr-review、/proof-of-work、/land、/handoff 等
- 大任务自动拆分给后台子代理（explore/implement/test/review/security）
- 会话沉淀机制：/harvest 生成技能、/share-learning 共享团队知识、/retro 周回顾

## 适用场景

- 团队统一编码代理的调试、评审与交付标准
- 让 'ship it' 在发布前强制跑真实构建与测试
- 跨会话保存与恢复任务状态并同步到 GitHub issue

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Engine gives Claude Code, Codex, and Google Antigravity the Darkroom engineering team's
> L4: standards, task workflows, safety checks, and proof gates. One installer applies the team setup
> L19: Install and authenticate the products you use. Engine configures

## 星数曲线

```mermaid
xychart-beta
    title "darkroomengineering/engine 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 56 --> 59
    line [58, 57, 58]
```

2026-12-13 58 → 2026-12-18 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5a69bce93ac8` · [字段定义](../../DATASET.md)*
