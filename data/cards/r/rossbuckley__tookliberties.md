# rossbuckley/tookliberties

⭐ 18 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/rossbuckley/tookliberties) · [官网](https://tookliberties.com) · 个人维护

**审查 AI 生成的 PR：捕捉未经要求的测试改写与 CI 关闭**

单文件、零依赖的静态扫描工具：读取 diff 与任务描述（标题/描述或 --ask），用确定性规则检查 AI 编写的提交中未经要求的变化，如测试期望被改写、防护检查被删除、CI 任务被关闭、与请求相悖的改动，按可撤销难度排序输出。无需 API key、无模型读取代码、默认无网络调用。可作为 CLI、GitHub Action 或 Git/agent 钩子运行；--deep 为可选的模型辅助分析（脱敏后发送 diff）。作者自述约四成发现为误报。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测 50+ 种决策类型：改写测试、删除检查、关闭 CI、泄露密钥等
- 单文件零依赖，默认无网络调用，无需 API key
- 支持 GitHub Action、Git/agent 钩子、--json 等多种输出格式
- 可选 --deep 模型辅助分析，凭据脱敏后发送

## 适用场景

- 审查 coding agent 写的 PR 是否偷改测试或删检查
- 在 CI 中对难以撤销的 AI 改动自动评论或失败
- 为 Git 提交和 push 添加钩子拦截危险改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **Finds the things an AI-written pull request changed that nobody asked for: rewritten test expectations, dropped ch
> L11: One file. No dependencies. No account, no API key, and no model reading your code.
> L151: More than 50 decision types are checked using deterministic patterns and repository context. Some security-sensiti

## 星数曲线

```mermaid
xychart-beta
    title "rossbuckley/tookliberties 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 19
    line [6, 10, 13, 15, 16, 18, 18]
```

2026-12-25 6 → 2027-01-02 18（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `16162125b205` · [字段定义](../../DATASET.md)*
