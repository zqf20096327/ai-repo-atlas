# atte500/TeDDy

⭐ 36 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/atte500/TeDDy) · [官网](https://pypi.org/project/teddy-cli) · 个人维护

**面向开发者的本地优先软件工程 harness，规范化 AI 编码流程**

TeDDy 是一个 Python 编写的本地优先编码 agent harness，将 TDD、六边形架构、迭代增量交付等工程实践嵌入 agent 工作流，把验证与对齐前置以应对代码缺陷与意图偏差。内置 Pathfinder、Architect、Prototyper、Developer、Debugger、Assistant 等分工 agent，以 Markdown 文档（规范、架构契约、垂直切片）作为流程中介，全程无云依赖、无遥测，会话历史可审计、prompt 可定制。通过 uv/pip 安装，Python 3.11+，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Markdown 为界面：规范、契约、切片等活文档中介整个 SDLC
- 本地优先：无云依赖、无专有数据库、无遥测，兼容现有终端/Git/编辑器
- 多角色 agent 结构化流程（Pathfinder/Architect/Developer/Debugger 等）
- 会话不可变历史，agent 推理可追溯、可脚本解析

## 适用场景

- 团队希望在 AI 编码流程中强制执行 TDD 与架构契约
- 用本地 Markdown 文档治理和审计 agent 的开发过程
- 定制 agent prompt 与质量门禁以匹配团队自身工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: TeDDy: The opinionated software engineering harness - Because you should own the means of development
> L35: Skills are designed for task-specific procedures, but stretching them to manage the entire software delivery lifecy
> L48: 2. **Local-first architecture.** Inspired by the UNIX philosophy of small, sharp tools, TeDDy runs entirely inside 

## 星数曲线

```mermaid
xychart-beta
    title "atte500/TeDDy 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-22"]
    y-axis "stars" 29 --> 37
    line [30, 31, 32, 33, 34, 35, 36, 36]
```

2026-11-23 30 → 2026-12-22 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `69ec20eddba3` · [字段定义](../../DATASET.md)*
