# PyModel/jev-judge-mcp

⭐ 49 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/PyModel/jev-judge-mcp) · 组织维护

**为 MCP 编码 agent 提供 15 个类型化判断工具的服务器**

一个 MCP 服务器（stdio），为编码 agent 提供基于 TypeSafe Jev 模型的 15 个判断工具：verify、screen、find、classify、rerank、decide、compare、extract、review、gate、score 等。agent 提交证据与可枚举问题，模型返回概率，策略层将其转为 auto/review/escalate 三种动作。要求 Python 3.12+、uv、POSIX 系统与 TypeSafe API key；通过 PyPI 包配合 uvx 安装，installer 可自动写入 Claude Code、Cursor、Codex 等 agent 配置。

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

- 15 个类型化判断工具：验证、筛查、查找、分类、重排、评分等
- 四阶段决策管线：check、find、decide、ship，策略输出 auto/review/escalate
- installer 自动写入 8 种 agent 的 MCP 配置，支持 --dry-run 与 --remove
- 提供非 MCP 客户端的 CLI 路径（jev-judge-mcp judge / gate）

## 适用场景

- 检查 agent 声称的完成状态是否与 diff 和测试日志相符
- 读取网页前筛查提示注入
- 对 PR 描述中的声明逐条核实是否被来源支持
- 对工单或条目按目录批量分类打标

## 场景标签

`模型评测` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: An MCP server that gives your coding agent fifteen judgment tools backed by TypeSafe's Jev model. The agent hands a
> L50: Restart your agent. The tools show up as `jev_verify`, `jev_gate`, and so on (`mcp__jev__*` in Claude Code).

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/jev-judge-mcp 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-10", "2026-12-03"]
    y-axis "stars" 47 --> 50
    line [49, 48, 49, 49]
```

2026-10-31 49 → 2026-12-03 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `30b0a27e34f8` · [字段定义](../../DATASET.md)*
