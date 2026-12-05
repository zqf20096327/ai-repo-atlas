# rossoctl/context-guru

⭐ 78 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/rossoctl/context-guru) · [官网](https://rossoctl.github.io/context-guru/) · 个人维护

**为 AI 编码 agent 优化上下文以降低 token 成本与延迟**

以代理（proxy）加插件形式工作的上下文工程工具：通过削减冗余工具输出、折叠被取代的运行、压缩历史轮次以及保持 prompt cache 热度来降低 agent 的 API 开销。以五级预设（off 至 ultrahigh）提供渐进的省费策略，其中确定性裁剪不调用模型，更高档位引入辅助模型做相关性筛选与摘要。提供状态栏实时显示节省金额、缓存时钟与上下文占用，以及 insights 命令输出节省归因。当前支持 Claude Code，Codex、Pi、OpenCode 为实验性支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两级优化路径：少携带上下文 + 让保留内容保持可缓存
- off/conservative/medium/high/xhigh/ultrahigh 六档努力阶梯预设
- 状态栏实时显示节省金额、cache 时钟、上下文填充与 keep-alive
- /context-guru:insights 输出节省归因、缓存未命中原因与未用工具成本

## 适用场景

- 为 Claude Code 会话降低长周期开发中的 API 账单
- 排查携带大量从未使用的工具定义造成的缓存开销
- 管理多个 subagent 会话的上下文与缓存策略

## 场景标签

 · 领域:LLM 基础设施/agent 工具链

## 证据(README 行号)

> L5: **Provider-agnostic context engineering for LLM agents.**
> L14: context-guru cuts the token cost of your agent's traffic in two ways: **carry less context**
> L97: Claude Code applies the change at the next proxy start; Codex restarts its owned proxy after the

## 星数曲线

```mermaid
xychart-beta
    title "rossoctl/context-guru 星数(近 9 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-05"]
    y-axis "stars" 69 --> 79
    line [71, 70, 73, 74, 75, 76, 77, 78, 78]
```

2026-11-02 71 → 2026-12-05 78（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `409cba15835f` · [字段定义](../../DATASET.md)*
