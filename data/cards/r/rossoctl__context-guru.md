# rossoctl/context-guru

⭐ 78 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/rossoctl/context-guru) · [官网](https://rossoctl.github.io/context-guru/) · 个人维护

**为 AI 编码代理做上下文与缓存优化以降低 token 成本**

以代理层/插件形式接入 Claude Code 与 Codex 等 AI 编码客户端，通过两条路径降低代理流量成本：减少携带的上下文（裁剪工具输出、折叠过时运行、接近窗口上限时压缩摘要），以及降低仍需携带内容的费用（保持 prompt 缓存温热、拆分易变尾部使系统提示可缓存）。提供 off 到 ultrahigh 六档预设，其中 medium 及以上会调用廉价模型做相关性保留与后台摘要；ultrahigh 为实验性的工具延迟加载。包含状态栏实时节省展示、insights 分析命令与仪表盘，用 Go 编写（仓库语言标签 Go，badge 显示 Go 1.26），以 Apache-2.0 许可发布。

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

- off 至 ultrahigh 六档预设的努力阶梯，逐级叠加裁剪与压缩策略
- 多种缓存保温策略（auto 心跳 ping、1 小时层级写入）
- 状态栏实时展示节省金额、缓存时钟与上下文填充，insights 命令输出节省明细
- 支持 Claude Code 与 Codex（实验性）、OpenCode 与 Pi（实验性）

## 适用场景

- 降低 AI 编码代理会话的 API 账单成本
- 分析代理会话中未使用工具与缓存失效带来的开销
- 长会话中在接近上下文窗口上限时自动压缩历史

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L5: **Provider-agnostic context engineering for LLM agents.**
> L23: Context Guru saves 15–35% of your API cost in four ways: smaller tool outputs (~1%), tool search for MCP and skills

## 星数曲线

```mermaid
xychart-beta
    title "rossoctl/context-guru 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-07"]
    y-axis "stars" 69 --> 79
    line [70, 73, 74, 75, 76, 77, 78, 78]
```

2026-11-07 70 → 2026-12-07 78（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b53a0a480445` · [字段定义](../../DATASET.md)*
