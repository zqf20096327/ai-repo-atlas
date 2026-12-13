# HKUDS/Game-Anything

⭐ 6,288 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**把想学的内容交给 AI 助手生成可玩的教育游戏**

Game-Anything 提供一套 ga 命令行工具与 agent API，运行在用户的 AI 编码助手中：用户用一句话描述学习目标，助手经澄清、模板初始化、灰盒试玩、两三轮修订、ga verify 校验后产出浏览器游戏，规则将知识内嵌为玩法。项目含 16 个首发游戏的 GameHub 社区仓库与 AGX 线上 agent 竞技环境，同一游戏也可作为 agent 训练环境。要求 Node.js 20.10+ 与 Python 3.10+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ga CLI 工作流：init/spec-check/checkpoint/verify/serve/export 全流程命令
- 游戏规则即知识：通过决策、即时反馈与重玩学习概念
- 每个游戏同时是 AI agent 训练环境（AGX 竞技场）
- GameHub 社区仓库与游戏 Mod 机制

## 适用场景

- 把算法、乐理、法学等概念做成互动小游戏辅助教学
- 让 AI agent 在同一游戏环境中训练与对战
- 在 GameHub 浏览和分享社区生成的学习游戏
- 教师导出单文件游戏离线发给学生

## 场景标签

`强化学习` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L85:  Describe your learning goal to your AI coding assistant. With Game-Anything, it turns the goal into a browser game
> L155: Game-Anything works inside your AI coding assistant. Quick start lists the supported assistants and how to install
> L159: A request like this became **Big-O Warehouse**. To play it, install the dependencies and run `node harness/cli/ga.

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 6862
    line [539, 2593, 5008, 5950, 6288]
```

2026-12-07 539 → 2026-12-13 6,288（+5,749）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6587819c1dce` · [字段定义](../../DATASET.md)*
