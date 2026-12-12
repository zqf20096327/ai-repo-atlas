# chenweil/skillcaddy

⭐ 33 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/chenweil/skillcaddy) · [官网](https://skillcaddy.51ai.vip) · 个人维护 · 中文 README

**本地 AI 技能中央库：按需 symlink 到各项目与 agent 目录**

Node.js 工具，用一个库目录（official/github/personal/archived 四类来源）作为技能的唯一来源，通过 symlink 将技能按需启用到项目的 .agents/skills/、.claude/skills/、全局 ~/.agents/skills/、Hermes 与 CodeBuddy 目录，供 Claude Code、Codex、OpenCode、Pi 等读取。提供 Web 管理器（127.0.0.1:4173）、终端 TUI（14 个菜单项）与全局 CLI，含去重别名、损坏链接诊断、Git 源批量 fast-forward 更新。安装与升级不触碰库内容，禁用仅移除 symlink。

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

- 单一库目录 + 按 symlink 启用，不复制文件到项目
- 一次启用经由标准路径到达 Claude Code、Codex、OpenCode、Pi
- 项目/全局/Hermes/CodeBuddy 四个作用域独立启用与追踪
- npx/npm/brew/shell 脚本/源码五种获取方式，Web 与 TUI 双管理界面

## 适用场景

- 多个项目复用同一套 agent 技能而避免多份漂移副本
- 小团队将共享技能标准化为统一库
- 技能作者在库中维护并发布可复用技能
- headless 环境用 TUI 键盘管理技能链接

## 场景标签

 · 领域:开发者工具/AI agent 基础设施

## 证据(README 行号)

> L5: Local AI skills central library + scoped symlink enablement. One library directory holds every skill source; symlink
> L25: - **Multi-Agent by default** — one symlink reaches Claude Code, Codex, OpenCode, Pi via their standard paths
> L17: Skillcaddy fixes this with one library directory as the source of truth and explicit project/global/Hermes symlink 

## 星数曲线

```mermaid
xychart-beta
    title "chenweil/skillcaddy 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-09", "2026-12-12"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-13 31 → 2026-12-12 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a1164c7dad7c` · [字段定义](../../DATASET.md)*
