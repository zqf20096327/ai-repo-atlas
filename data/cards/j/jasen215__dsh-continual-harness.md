# jasen215/dsh-continual-harness

⭐ 21 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jasen215/dsh-continual-harness) · 个人维护 · 中文 README

**给 DSH 代理插件提供持续学习与持久记忆**

DeepSeek Harness（DSH）的插件包，为 AI 代理提供持续学习机制：通过持久记忆、按轮次间隔自动执行的 LLM 审查-计划-应用流程、跨会话经验共享（harness_state.json + append-only 历史文件）以及按 id 回滚来形成计划→验证→应用→回滚的闭环。经验条目分 prompt/memory/skill/subagent 四类，支持 ranked 注入、A/B 基准验证、每提交条目增长上限与全局写入审批开关。通过 dsh plugin 命令挂载到 profile，需宿主加载 tools/agents/session/llm 等能力插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动审查→计划→应用→按 id 回滚的精炼闭环
- 跨会话经验以 prompt/memory/skill/subagent 四类条目持久化并按排名注入上下文
- harness_benchmark 工具做参考快照与候选差异的 A/B 验证
- 影响最小化、合法性强拒与必要性软门禁三重写路径防护

## 适用场景

- 让 DSH 代理在多轮会话间积累并固化经验
- 在代理自动改写提示词/记忆前用冻结用例验证改动
- 需要可回滚的代理配置精炼流程

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L12: A **DeepSeek Harness (DSH) plugin for self-improving AI agents**, providing continual learning through persistent m
> L65: Any dsh plugin can read and write experience through this protocol (write state files, append history, publish even

## 星数曲线

```mermaid
xychart-beta
    title "jasen215/dsh-continual-harness 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-14", "2026-12-17", "2026-12-20"]
    y-axis "stars" 16 --> 23
    line [17, 18, 19, 20, 21, 22, 21, 21]
```

2026-11-21 17 → 2026-12-20 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3d8c478f0b54` · [字段定义](../../DATASET.md)*
