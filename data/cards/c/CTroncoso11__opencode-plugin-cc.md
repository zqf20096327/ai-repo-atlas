# CTroncoso11/opencode-plugin-cc

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/CTroncoso11/opencode-plugin-cc) · 个人维护

**在 Claude Code 内调用 OpenCode 委派任务的插件**

一个 Claude Code 插件，通过 OpenCode V2 客户端 API 把编码、研究与代码审查任务委派给本地或云端 LLM，支持并行后台运行、git worktree 隔离、模型路由、成本预算控制与审计日志。以 Claude Code plugin marketplace 形式分发，需预先安装 OpenCode V2 并配置至少一个 provider，release 分支提供编译产物，无需 npm 构建；提供 doctor/heal 诊断命令。声明为独立社区项目，未在真实 macOS 上测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 /opencode:delegate 将任务委派给本地或云端模型，支持 --summary 减少 Claude token 消耗
- fanout/best-of 并行运行与模型对比，每个任务使用独立 git worktree
- 成本控制：--max-cost、每日预算、周/月预算与 CSV 报告导出
- 提供 MCP server、YAML flows、审批规则与哈希链审计日志

## 适用场景

- 在已有 Claude Code 工作流中改用其他模型执行编码任务
- 用本地 LLM 作为子代理降低 token 成本
- 对代码变更获取对抗性第二意见审查
- 并行跑多个委派任务并控制花费

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Multi-model agent orchestration for Claude Code through OpenCode.
> L47: This is a **Claude Code plugin**, not a native OpenCode plugin. It uses the
> L116: - Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "CTroncoso11/opencode-plugin-cc 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `82ed1fb46cab` · [字段定义](../../DATASET.md)*
