# theo-kirby/ouroboros

⭐ 33 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/theo-kirby/ouroboros) · [官网](https://borris.dev) · 个人维护

**长时程自主 agent 循环框架：以章程驱动三角色循环运行数小时**

一个面向长时间运行的 agent 编排框架：用户编写章程（使命、完成判据、约束、质量线），由 Claude Code、Codex 或 Pi 等 CLI 充当 actor/critic/scribe 或 worker/writer 角色循环执行，critic 对不合格更改回退、scribe 记录经过；章程不可被 agent 修改。提供 Python 3.12+ 的 uv 安装方式、YAML 配置（含回退 harness、用量窗口计量）、实时运行页面与海报/论文/产品报告模板输出，内存支持 Governor/Flywheel 图存储或 markdown 文件回退。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- actor-critic-scribe 循环：critic 只读评审并可回退不合格更改
- 章程（goal.md）不可被 agent 编辑，完成判据以可验证声明书写
- 用量限额切换回退 harness，支持 tmux/systemd 脱离终端长跑
- 运行页面与 poster/paper/product 报告模板，Pushover 告警

## 适用场景

- 让 agent 过夜自主推进研究或开发任务，早上审阅运行分支与报告
- 为长跑任务配置完成判据、约束与用量上限
- 生成研究成果的海报/论文式报告或开发进度报告

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L5:  Autonomous framework for long-running agents
> L17: guides Claude Code, Codex or Pi through a loop that runs for hours: one agent
> L28: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "theo-kirby/ouroboros 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-19", "2026-12-20"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-21 32 → 2026-12-20 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e07cacbe305f` · [字段定义](../../DATASET.md)*
