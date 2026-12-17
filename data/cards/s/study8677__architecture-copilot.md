# study8677/architecture-copilot

⭐ 90 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/study8677/architecture-copilot) · 个人维护 · 中文 README

**给 AI 编程工具用的架构引导 skill，先想清楚再写代码**

一组放置于 Claude Code / Cursor / OpenAI Codex 的 skill 文件（SKILL.md、.mdc 规则、AGENTS.md），在开新项目时通过「灵魂六问」「八步设计法」等固定引导流程持续提问，收敛输出架构全景图、数据模型、ADR、瓶颈预警与演进路线；对已有仓库则先读取代码与配置，输出证据表与改进建议。仓库另附四个只用 Python 标准库的离线体检样例及质量检查脚本与 CI。安装方式为把文件复制到对应 skills/rules 目录。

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

- 八阶段引导流程（0-7），产出架构图/数据模型/ADR/演进路线
- 支持 Claude Code、Cursor、OpenAI Codex 三种形态及任意 AI 粘贴提示词
- 四个离线体检样例只用 Python 标准库，无需 API 密钥
- 自带评测语料、结构检查脚本与 CI 验证

## 适用场景

- 新项目动工前用持续提问把架构想清楚
- 接手陌生仓库时从代码还原架构并排序技术债
- 架构演进评审时生成有证据的改进清单与护栏

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 一个给 **Claude Code / Cursor / OpenAI Codex** 用的「架构共创 + 真实仓库体检」skill。
> L45: 它遵循一套固定的引导流程(改编自 awesome-architecture 的「灵魂六问」与「八步设计法」):
> L86: |**Claude Code**|`skills/architecture-copilot/SKILL.md`|`~/.claude/skills/` 或项目 `.claude/skills/`|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/architecture-copilot 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-17"]
    y-axis "stars" 88 --> 91
    line [89, 90, 90]
```

2026-11-18 89 → 2026-12-17 90（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `90ee1dd982ee` · [字段定义](../../DATASET.md)*
