# jmylchreest/aide

⭐ 19 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jmylchreest/aide) · [官网](https://jmylchreest.github.io/aide/) · 个人维护

**为 AI 编码助手提供持久记忆与多智能体编排的插件**

以插件形式为 Claude Code、OpenCode 和 Codex CLI 三类 AI 编码助手提供持久记忆、决策记录、代码索引（tree-sitter 符号搜索与调用图）、静态分析与多智能体 Swarm 工作流。通过 MCP 工具与 markdown 技能（26 个内置，支持自定义）触发自然语言工作流；决策与记忆可导出为 markdown 经 git 在团队间共享。唯一运行时依赖是 Bun，Go 二进制随 npm 包自动下载。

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

- 跨会话持久记忆与架构决策记录，支持按层（个人/项目）管理
- 26 个内置 markdown 技能，自然语言模糊触发，支持自定义技能
- tree-sitter 代码索引、静态分析与代码库结构 Survey
- Swarm 多智能体并行执行含 SDLC 流水线（设计/测试/实现/验证/文档）

## 适用场景

- 让 AI 编码助手在新会话中记住项目决策与我的偏好
- 用 swarm 技能并行实现多个开发任务
- 索引代码库并让助手理解模块结构与技术栈
- 把团队决策导出为 markdown 提交到 git 共享

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: Persistent memory, code intelligence, and multi-agent orchestration for AI coding assistants. Works with **Claude Co
> L49: |**Skills**|26 built-in workflows triggered by natural language|
> L239: See the adapters documentation. AIDE's adapter architecture maps any tool's lifecycle events to shared core functi

## 星数曲线

```mermaid
xychart-beta
    title "jmylchreest/aide 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c48e7089e00b` · [字段定义](../../DATASET.md)*
