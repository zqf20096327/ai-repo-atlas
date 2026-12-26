# KaelLee335/agent-evaluation-platform

⭐ 64 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/KaelLee335/agent-evaluation-platform) · 个人维护 · 中文 README

**工具调用 Agent 的黑盒评测平台：可复现用例、确定性打分与回归门禁**

将被测 Agent 视为黑盒，用版本化 JSONL 用例集逐项核验工具选择与参数、事实陈述（required_facts/forbidden_claims）、内部状态匹配与可复现性；确定性规则评估器为默认裁决链，可选 LLM judge 仅作第二意见且不改写分数。Trace 存 SQLite 支持重放比对，含反事实测试与回归门禁，CI 仅跑离线步骤。通过 pip 以可编辑安装，自带仅用标准库的本地 Dashboard 读取 reports/*.jsonl 展示结果。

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

- 四个独立维度的确定性评分，不合并为单一分数
- 反事实测试：注入缺陷要求对应维度变红，防"满分假象"
- Trace 与观测契约存 SQLite，重放逐行重打分对比
- 可选 LLM judge（如 DeepSeek-V3.2）仅补充语义判断，不改规则裁决

## 适用场景

- 为客服/售后类工具调用 Agent 建立可复现的回归测试
- 在 CI 中通过 --verify 门禁拦截行为退化的版本
- 区分"回答成功但状态错误"与真正完成任务的用户
- 对 Agent 做安全违规（越权工具、未经确认的高风险操作）检测

## 场景标签

`模型评测` `网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: An independent agent evaluation platform: it treats the agent under test as a black box and uses a reproducible case
> L71: P1 adds general metric aggregation, automatic bad-case classification with a human-correction export, structured ob
> L41: After changing case definitions you must recompute `regression_deterministic.json`; otherwise `--verify` reports st

## 星数曲线

```mermaid
xychart-beta
    title "KaelLee335/agent-evaluation-platform 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-26"]
    y-axis "stars" 13 --> 73
    line [18, 66, 67, 68, 66, 64, 64]
```

2026-12-07 18 → 2026-12-26 64（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c390fde9669b` · [字段定义](../../DATASET.md)*
