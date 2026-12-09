# vxxqv/model-cost-replay

⭐ 4 · Go · MIT · 推送 2026-11-29 · [GitHub](https://github.com/vxxqv/model-cost-replay) · [官网](https://github.com/vxxqv/model-cost-replay/releases/latest) · 个人维护

**在 CI 中离线复算 LLM 成本并设预算门槛的工具**

以 Go 编写的 CLI 工具，读取两份匹配的 token 用量日志（JSONL）与两份费率表，将成本变化分解为用量变化与价格变化两部分输出。支持按 case ID 配对比较（调用次数可不同）、精确小数费率计算输入/缓存读/缓存写/输出四类 token，可设预算或最大涨幅阈值使 CI 失败，并导出含输入文件哈希的 case 级 JSON 报告。需自备费率表与标准化 token 计数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将成本变化分解为用量变化与价格变化
- 按 case ID 配对比较，允许调用次数不同
- --budget/--max-increase 阈值使 CI 失败
- 导出含输入文件哈希的 case 级 JSON 报告

## 适用场景

- 在 CI 中为模型或 prompt 更新设置成本上限
- 离线回答'这次变贵是因为 token 多了还是单价涨了'
- 按 case 级别审计多次运行的 LLM 成本明细

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **Did the new run get more expensive because it used more tokens, or because rates changed?** Model Cost Replay answ
> L9: - Set a budget or maximum increase. Export case-level results to JSON with input file hashes.

## 星数曲线

```mermaid
xychart-beta
    title "vxxqv/model-cost-replay 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-30 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e454f6bdbe66` · [字段定义](../../DATASET.md)*
