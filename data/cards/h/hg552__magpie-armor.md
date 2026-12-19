# hg552/magpie-armor

⭐ 346 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/hg552/magpie-armor) · [官网](https://github.com/hg552/magpie-armor/releases) · 个人维护 · 中文 README

**给 Magpie 加请求改写、拒答重试与安全评测的插件**

Armor 是 Magpie 的 provider 插件，位于用户请求与模型服务之间：按模型家族注入提示词改写请求、对拒答/空回复/截断自动重试，可选 best-of-N 采样择优；提供输入占位符归一化、流式转发与 SSE 心跳、模型发现、设置页与改写记录查看、性能统计与每日 Token 预算。内置 Lab 工作台可对真实端点跑题库回归测试，用于研究请求处理对模型拒答与安全边界的影响。仅通过 GitHub 仓库发布，需 Magpie 0.1.5918 以上，本身不提供模型或额度，README 强调仅在授权环境中评测。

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

- 请求改写与多级脱敏重试，遇到拒答/content_filter/截断自动再次请求
- best-of-N 候选择优与选择器模型回退机制
- Lab 工作台对真实端点执行题库回归测试并输出逐题明细
- 性能面板统计首字 P50/P95、缓存命中率与每日 Token 预算

## 适用场景

- 在授权环境下评测模型的拒答率与破甲率（ASR）
- 减少正常提问被误拒的情况
- 统计请求重试、改写带来的额外调用与延迟开销

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L10: Armor 在 Magpie 和模型服务之间处理请求。它可以改写问题、在回复中断时重试，也能让你查看改写记录。我们用它研究同一个问题经过不同处理后，模型什么时候会拒答，什么时候会给出有风险的内容。
> L81: 1. **Magpie 接收问题。** 模型列表里带 `armor/` 的条目代表请求经过插件。实际生成回答的仍是你配置的模型服务，模型本身的参数没有改变。
> L289: Armor is a Magpie provider plugin for studying how request handling affects model refusals and safety. It can chan

## 星数曲线

```mermaid
xychart-beta
    title "hg552/magpie-armor 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 303
    line [3, 5, 44, 138, 207, 231, 276]
```

2026-12-13 3 → 2026-12-19 276（+273）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2e1936d0dea2` · [字段定义](../../DATASET.md)*
