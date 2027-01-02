# atte500/TeDDy

⭐ 37 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/atte500/TeDDy) · [官网](https://pypi.org/project/teddy-cli) · 个人维护

**本地优先的 agent 软件工程流程框架：覆盖 SDLC 全周期**

以 CLI/TUI 形式运行的本地优先软件工程 harness，围绕 Markdown 文档组织整个软件交付生命周期：内置 Pathfinder、Prototyper、Architect、Developer、Debugger 五类 agent 与对应模板（里程碑、规格、设计、垂直切片、案例文件），结合 Design by Contract、六边形架构、TDD、spike 与垂直切片等实践来约束 agent 行为。项目在现有仓库内运行，无云依赖与遥测，规则、提示词、模板均以纯文本形式可定制。通过 uv 安装，需 Python 3.11+，许可证为 AGPL-3.0。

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

- 五类工作流 agent（Pathfinder/Prototyper/Architect/Developer/Debugger）配合 Markdown 模板
- Markdown 作为唯一接口：spec、架构契约、turn 记录均可在自有编辑器中读写与 diff
- 本地优先：在现有仓库内运行，无云依赖、专有数据库或遥测
- 治理规则（PROJECT.md/ARCHITECTURE.md）每轮被读取以约束 agent

## 适用场景

- 用结构化流程管理 AI agent 的软件开发全周期
- 在既有仓库中以 TDD 与垂直切片方式推进功能开发
- 把团队架构规范沉淀为 agent 可读取的规则与模板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L54: 2. **Local-first ownership.** Inspired by the UNIX philosophy of small, sharp tools, TeDDy runs inside your existin
> L69: Rather than forcing a rigid linear pipeline, TeDDy's SDLC is composed of two kinds of modular building blocks: **te
> L71: |Agent|Relevant Templates|What it does|

## 星数曲线

```mermaid
xychart-beta
    title "atte500/TeDDy 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-21", "2027-01-02"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 35, 36, 36]
```

2026-12-04 32 → 2027-01-02 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `154a11a47a9c` · [字段定义](../../DATASET.md)*
