# KaelLee335/agent-evaluation-platform

⭐ 66 · Python · 推送 2026-12-07 · [GitHub](https://github.com/KaelLee335/agent-evaluation-platform) · 个人维护 · 中文 README

**面向 tool-calling agent 的黑盒评测平台：可复现基准与回归门禁**

将被测 agent 视为黑盒，用版本化的 JSONL 案例集（企业售后 18 例 + 通用 tool_calling 数据集）逐项度量工具选择、参数、事实约束、状态匹配与安全合规；确定性规则评估器产出四维独立分数并落库 SQLite，支持 trace 重放逐行比对与反事实测试。可选 LLM judge 仅作语义第二意见，不改变确定性得分；提供 Run ID/数据集指纹的回归门禁与成对比较。CI 仅跑离线步骤，无需 API key 或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性评估器覆盖工具、参数、状态、事实约束与安全维度，且不合并为单一分数
- trace 存 SQLite，可重放并逐行比对得分，配合数据集指纹做回归门禁
- 反事实测试：注入缺陷验证评分链能抓到 task_success 漏掉的安全违规
- 可选 LLM judge 提供语义第二意见，必须给理由且不改规则判定

## 适用场景

- 上线前对客服 agent 的工具调用正确性做回归测试
- 排查 agent 失败原因是模型、路由还是数据
- 对不同模型/配置的 agent 做成对比较

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: An independent agent evaluation platform: it treats the agent under test as a black box and uses a reproducible case
> L44: The general P0 path exists alongside the Enterprise Support entry point above. It provides a versioned `GeneralCase

## 星数曲线

```mermaid
xychart-beta
    title "KaelLee335/agent-evaluation-platform 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 14 --> 70
    line [18, 66]
```

2026-12-07 18 → 2026-12-09 66（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d7405435b433` · [字段定义](../../DATASET.md)*
