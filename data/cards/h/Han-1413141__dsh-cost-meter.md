# Han-1413141/dsh-cost-meter

⭐ 811 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Han-1413141/dsh-cost-meter) · 个人维护 · 中文 README

**DeepSeek Harness 的成本与额度追踪插件，双语界面**

以 DSH 插件形式安装的成本追踪组件：按会话、模型和调用记录费用与 token 用量，汇总账户余额、订阅额度与预算，区分 API 计费与 Plan 等价值，支持多供应商价格同步、峰谷时段提醒与中英文界面。可从侧边栏、输入区等位置展示数据，支持历史导入、保留与存储控制，并提供统计导出功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按会话/模型/调用三个维度记录成本与 token，含 parent/subagent 成本归属
- 聚合多供应商订阅额度与余额（Codex/ChatGPT、Claude、GLM、Kimi、Qianwen 等）
- 同步 DeepSeek 官方价格与 OpenRouter 目录，支持峰谷分时提醒与预算通知
- 中英双语 UI、暗色主题与移动端布局

## 适用场景

- 追踪 DeepSeek Harness 各会话的 API 花费与 token 用量
- 集中查看多个模型服务的订阅额度与余额
- 按日/月/累计预算控制 LLM 开支并在峰谷切换前收到提醒

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3:  Cost tracking and subscription quotas for DeepSeek Harness
> L14: Track costs and tokens by conversation, model and call. View account balances, subscription quotas and budgets toge

## 星数曲线

```mermaid
xychart-beta
    title "Han-1413141/dsh-cost-meter 星数(近 24 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 666 --> 824
    line [679, 686, 695, 701, 707, 716, 720, 728, 737, 741, 746, 751, 757, 764, 771, 774, 786, 791, 794, 799, 801, 804, 811, 811]
```

2026-11-12 679 → 2026-12-11 811（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cf50514c42ae` · [字段定义](../../DATASET.md)*
