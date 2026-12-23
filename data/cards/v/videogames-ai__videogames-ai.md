# videogames-ai/videogames-ai

⭐ 42 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/videogames-ai/videogames-ai) · [官网](https://www.videogames.ai) · 组织维护

**为研究者在复古游戏上构建和评估游戏智能体的 Python SDK**

提供 Python SDK（安装后含 `vgsai` 命令与 `videogames_ai` 模块），每个游戏仓库自带 runner、观测与入门项目；支持构建 agent、跑基准测试、在单机或实验性联网对局中运行私有比赛，模型与数据保留在本地。NHL94 为研究环境，真实对局需用户自备兼容 ROM。提供 CLI 参考、Python API 文档与离线测试套件（使用合成游戏）。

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

- pip 安装的 SDK，含 vgsai 命令与 videogames_ai 模块
- 单机或实验性联网的 AI vs AI 私有对局，agent 与模型留在本地
- 入门阶段无需账号与 ROM 即可测试首个 agent
- 支持 Codex 与 Claude Code 调用其 agent skill

## 适用场景

- 在 NHL94 等复古游戏上训练强化学习 agent 并跑基准
- 与另一名研究者进行本地化对局实验
- 为复古游戏贡献新的游戏集成

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3: Build and evaluate private game-playing agents in Python. Each game repository provides its own runner, observations
> L17: - Build an agent and benchmark it.

## 星数曲线

```mermaid
xychart-beta
    title "videogames-ai/videogames-ai 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-20 42 → 2026-12-23 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5e11c34c6a24` · [字段定义](../../DATASET.md)*
