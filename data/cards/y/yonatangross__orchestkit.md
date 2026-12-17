# yonatangross/orchestkit

⭐ 322 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**面向 Claude Code 等 coding agent 的技能/代理/钩子插件包**

以 Claude Code 插件形式发布的开源（MIT）集合，提供 35 个技能、30 个专业代理与 9 个防害钩子，覆盖 FastAPI、React 19、测试、安全、数据库设计等工作流，并为 Cursor、Codex、Devin、Pi、Antigravity 等 8 个宿主提供打包与适配。技能按需加载，钩子在本机拦截密钥泄露、破坏性命令、网络执行并做输出脱敏，数据仅写入本地文件，钩子不发起网络调用。Context7 为外部前置依赖，需用户自行配置 MCP。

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

- 35 skills / 30 agents / 9 hooks 的插件集合，按宿主分发打包
- 8 个宿主支持矩阵，标注各宿主的技能/代理/钩子可用状态
- 9 个钩子做密钥防护、破坏性命令拦截、MCP 输出脱敏
- orks:setup 向导扫描仓库并写 MCP 配置

## 适用场景

- 为 Claude Code 会话提供项目栈与工程模式的持久知识
- 在 Cursor/Codex 等其他 coding agent 中复用同一套技能
- 在提交、评审、部署流程中自动拦截危险命令与密钥泄露

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L106: |** 35 Skills**|Workflows, FastAPI, React 19, testing, security, database design, loaded on-demand with zero overh
> L171: OrchestKit registers 9 hooks, all harm prevention: one process runs the

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 304 --> 322
    line [305, 306, 309, 311, 312, 313, 315, 317, 318, 319, 320, 321, 321]
```

2026-11-18 305 → 2026-12-17 321（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2bed7fd804eb` · [字段定义](../../DATASET.md)*
