# Whaocaii/ai-game-skills

⭐ 10 · Python · MIT · 推送 2026-09-07 · [GitHub](https://github.com/Whaocaii/ai-game-skills) · 个人维护 · 中文 README

**面向 AI 辅助游戏开发的 24 个 Agent Skill 工作流库**

个人维护的 Agent Skill 库，把游戏设计与开发任务整理成可执行工作流：涵盖数值平衡与经济、H5 QTE 构建、自由输入结算、背包/体力/昼夜等系统、打击感与震屏等表现模块。每个 Skill 为 SKILL.md 入口文件，配套 Python 校验器与 JavaScript 示例；Agent 经 catalog.json 的中英文检索字段定位并读取模块。安装需 Git 与 Python 3.9+，默认装入 Codex skills 目录；本版不含游戏引擎、生图工具或模型服务，真实 LLM 接入由项目服务端完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个 Skill 覆盖数值、系统、交互与表现四类游戏开发任务
- catalog.json 提供中英文检索字段供 Agent 定位模块
- 附 Python 校验脚本与可离线运行的自由输入 JavaScript 控制器
- 安装器不覆盖已修改的同名 Skill

## 适用场景

- 让 Agent 按工作流分析塔防或幸存者类游戏的数值节奏
- 校验背包满仓购买等边界逻辑并生成测试
- 改善近战打击感、震屏等游戏反馈表现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: 面向 AI 辅助游戏设计与开发的个人 Skill 库。把游戏任务整理成 Agent 可以执行的输入约定、判断步骤、交付要求和检查方法，持续积累数值、系统、交互与表现方面的工作流。
> L9: 当前提供 **24 个游戏 Skill**。包含 24 个基础工作流，由维护者主导方向，使用 AI 辅助编写与维护。编写说明见 DEVELOPMENT.md。

## 星数曲线

```mermaid
xychart-beta
    title "Whaocaii/ai-game-skills 星数(近 3 点)"
    x-axis ["2026-10-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 10, 10]
```

2026-10-18 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0226e1d647d3` · [字段定义](../../DATASET.md)*
