# RoboDK/RoboDK-Agent-Skills

⭐ 21 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/RoboDK/RoboDK-Agent-Skills) · [官网](https://robodk.com/) · 组织维护

**教 AI agent 操作 RoboDK 的技能集：从描述生成机器人程序**

RoboDK 官方发布的 agent 技能集合，以 SKILL.md 形式供 Claude Code 等支持该格式的 AI 编码 agent 读取。包含 9 个技能，覆盖 RoboDK API 代码编写与移植、参数化单元组件建模、工位结构审计、后处理器与机器人驱动开发、Add-in/插件构建、自定义运动学库，以及经驱动器控制真实机器人（每次动作需显式确认）。要求已安装 RoboDK 与 Python 3.9+；通过脚本将技能软链接到 agent 的技能目录，或手动复制文件夹。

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

- 9 个技能覆盖 API 编码、建模、审计、后处理器、驱动、Add-in、插件、运动学、真机控制
- robodk-api 技能内置 robodk 包，支持离线查询 API 签名
- 真机控制技能在每次动作前要求显式确认，其余技能仅限仿真
- 提供软链接安装脚本，git pull 即可更新技能

## 适用场景

- 用自然语言描述并让 agent 搭建、仿真机器人单元
- 让 agent 编写或移植 RoboDK API 代码
- 为 ABB/FANUC/KUKA/UR 等控制器生成真实程序
- 排查后处理器生成的程序错误

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: RoboDK Agent Skills teach AI agents such as Claude Code how to work with
> L34: Each skill's `SKILL.md` documents when to use it, the exact commands and API calls, and the

## 星数曲线

```mermaid
xychart-beta
    title "RoboDK/RoboDK-Agent-Skills 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 22
    line [11, 12, 13, 18, 19, 20, 21, 21]
```

2026-12-04 11 → 2027-01-02 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `111d986f5b91` · [字段定义](../../DATASET.md)*
