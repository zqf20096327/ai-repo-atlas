# motif-agent/motif-agent

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/motif-agent/motif-agent) · [官网](https://github.com/motif-agent/motif-doc) · 组织维护

**Python agent 运行时：调用前授权、发送前验证模型与工具调用**

Motif 是一个 Python agent 运行时（Python 3.12+，Apache 2.0），在托管模型调用与工具调用运行前进行授权，并在应用发送结果前验证输出。机制包括 OutputGate 对既有输出做门控（示例中：无来源支持的引用被 block，有来源的被 release）、run 上下文或配置的 SDK bridge 接管需授权的调用，应用保留交付与直接 SDK 调用的所有权。提供 CLI demo、trace 检查与 viewer，示例无需 API key 即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型/工具调用运行前授权与结果发送前验证
- OutputGate 可直接作用于既有输出，无需改动调用流程
- blocked 运行可通过 trace 与 viewer 检查审计
- Quick Start 示例无需 API key

## 适用场景

- 为现有 agent 的输出加一道来源验证门控
- 拦截无证据支持的引用类回答
- 对高风险模型/工具调用建立授权与审计流程

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: A Python agent runtime that authorizes managed model and tool calls before they run and verifies results before your
> L46: Start with `OutputGate` for existing outputs. Use the run context or a configured SDK bridge for calls you want Mot

## 星数曲线

```mermaid
xychart-beta
    title "motif-agent/motif-agent 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12"]
    y-axis "stars" 8 --> 15
    line [9, 14, 14]
```

2026-12-02 9 → 2026-12-12 14（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `e6175e4cc51a` · [字段定义](../../DATASET.md)*
