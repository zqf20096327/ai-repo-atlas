# FridrichMethod/awesome-skills

⭐ 20 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/FridrichMethod/awesome-skills) · [官网](https://github.com/FridrichMethod/awesome-skills/blob/main/docs/catalog.md) · 个人维护 · 中文 README

**面向 Codex 与 Claude Code 的可检索科研技能库**

为 Codex 与 Claude Code 提供的科研技能集合，支持离线检索目录并按任务选择安装哪些技能。安装器提供三档方案：Starter（搜索路由+8个技能）、Curated（精选生物学/ML/科研/通用工具）、Workstation（全量库）。覆盖蛋白质结构检查、模型评估、论文阅读、学术写作、科学可视化等任务，技能以 $name 或 /name 方式在客户端会话中调用。运行依赖 Git 与 Python 3.11+，通过 shell 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线目录检索，可控制模型可见的技能集合
- 三档安装方案：Starter/Curated/Workstation
- 覆盖蛋白质结构、模型评估、论文写作、幻灯片等科研任务
- 提供 install.sh 一键安装脚本

## 适用场景

- 让 Codex/Claude Code 按科研任务查找并加载对应技能
- 检索蛋白质结构、文献、可视化等领域的技能
- 控制 agent 会话中可见技能的范围

## 场景标签

`编码 Agent` `精选清单` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L3: **Research skills for Codex and Claude Code.** Search offline and choose what the model sees.
> L29: - 1 **Starter** (default) gives you a search router and eight skills you can call by name.

## 星数曲线

```mermaid
xychart-beta
    title "FridrichMethod/awesome-skills 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-18 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7702609bd75a` · [字段定义](../../DATASET.md)*
