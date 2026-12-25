# chenlongapps/opencode-token-usage

⭐ 11 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/chenlongapps/opencode-token-usage) · [官网](https://www.npmjs.com/package/@chenlongapps/opencode-token-usage) · 个人维护 · 中文 README

**OpenCode 2 终端插件：监控会话树 token 用量与成本**

面向 OpenCode 2 的社区插件，在终端界面内提供会话树的 token 统计、上下文窗口占用、按模型估算的成本以及 TPS/TTFT/运行时长等性能指标。通过 npm 以插件形式安装，要求 OpenCode 2 与 Node.js 22+。统计覆盖未打开的 subagent 并对 fork 继承历史去重；侧边栏面板与 /token-usage 命令查看明细；成本为内置价格快照估算，非供应商账单。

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

- 会话树级 token 统计（输入/输出/推理/缓存），含未打开 subagent 且 fork 历史去重
- 上下文窗口占用与 prompt 构成分解估算
- 按实际模型定价的成本估算与每模型费率展示
- TPS、TTFT 与运行时长等性能指标监控

## 适用场景

- 监控 OpenCode 长会话的上下文窗口占用避免溢出
- 查看会话及 subagent 的 token 与估算成本分布
- 评估不同模型调用的吞吐与首 token 延迟

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L26: **opencode-token-usage** is a community plugin that brings token usage, context window occupancy, estimated cost an
> L28: Use it to see how many tokens a session and its subagents consume, how full the current context window is, and how 

## 星数曲线

```mermaid
xychart-beta
    title "chenlongapps/opencode-token-usage 星数(近 4 点)"
    x-axis ["2026-10-30", "2026-11-30", "2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 12
    line [3, 10, 11, 11]
```

2026-10-30 3 → 2026-12-25 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9c5f2f43f132` · [字段定义](../../DATASET.md)*
