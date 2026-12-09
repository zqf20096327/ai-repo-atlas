# saubakirov/trace-first-starter

⭐ 33 · HTML · MIT · 推送 2026-11-19 · [GitHub](https://github.com/saubakirov/trace-first-starter) · [官网](https://tfw.saubakirov.kz/) · 个人维护

**人机协作的轨迹留存工作法与项目入门模板**

Trace-First Workflow（TFW）是一套人机协作方法论及其入门工程：以「Trace」（筛选后的持久上下文）记录决策、结果、证据、限制与续作入口，使后续人员或 AI 会话可检查并可继续。提供 Assisted 与 Full 两个 Edition，后者含 HL→RES→TS→ONB→RF→REVIEW 生命周期、/tfw-plan 等命令式工作流与模板目录。安装方式为按 tag 做 git sparse-checkout 后将 Edition 内容复制进项目根目录；不含模型输出生成，依赖可读写项目文件的任意 AI 工具。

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

- Assisted/Full 双 Edition，按工作规模与风险选择
- /tfw-plan、/tfw-handoff、/tfw-review 等 10+ 工作流命令
- 为 Claude Code、Cursor、Antigravity、Codex 提供适配模板
- 域无关：适用于软件、分析、研究、写作、教学等

## 适用场景

- 新项目从零建立可检查的决策与证据留痕
- 已有项目引入 TFW 并保留既有状态迁移
- 团队交接时让下一位成员或 AI 会话读取完整上下文继续工作

## 场景标签

`知识库管理` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L21: Trace-First Workflow (TFW) makes that work inspectable and continuable. **TFW is a methodology for joint human–AI w
> L103: **Which AI tools work with TFW?**
> L104: Any tool that can read project files can follow the method. Adapter templates exist for Claude Code, Cursor, Antig

## 星数曲线

```mermaid
xychart-beta
    title "saubakirov/trace-first-starter 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-14", "2026-11-16", "2026-11-28", "2026-12-09"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-10 30 → 2026-12-09 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3cb884169bd7` · [字段定义](../../DATASET.md)*
