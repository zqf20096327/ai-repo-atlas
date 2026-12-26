# jmylchreest/aide

⭐ 19 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jmylchreest/aide) · [官网](https://jmylchreest.github.io/aide/) · 个人维护

**为 AI 编码助手提供持久记忆与多智能体编排的工具**

以插件/CLI 形式为 Claude Code、Google Antigravity、OpenCode、Codex CLI 提供：跨会话记忆与决策记录、基于 tree-sitter 的代码索引与静态分析、代码库结构勘测、30 个自然语言触发的工作流技能，以及并行多智能体 Swarm（含 SDLC 流水线）。通过 MCP 工具与适配器架构接入各助手。唯一运行时依赖为 Bun，Go 二进制随 npm 包自动落盘；导出的决策/记忆为 git 友好的 markdown，可被未安装本工具的助手读取。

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

- 跨会话持久记忆与决策记录，append-only 且可经 git 团队共享
- tree-sitter 代码索引：符号搜索、调用图、引用与变更热点
- 30 个内置技能 + 自定义 markdown 技能自动发现
- Swarm 多智能体并行执行设计-测试-实现-验证-文档流水线

## 适用场景

- 让编码助手记住项目架构决策并在每次会话强制执行
- 用并行 agent 同时实现多个 dashboard 故事
- 导入 Go/Rust/GitHub Actions 最佳实践蓝图并自定义
- 导出团队决策到 markdown 供队友的助手自动导入

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: Persistent memory, code intelligence, and multi-agent orchestration for AI coding assistants. Works with **Claude Co
> L8: **Prerequisite:** Bun — the only runtime dependency. The Go binary downloads automatically.

## 星数曲线

```mermaid
xychart-beta
    title "jmylchreest/aide 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ef811dc12481` · [字段定义](../../DATASET.md)*
