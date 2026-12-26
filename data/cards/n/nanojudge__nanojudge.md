# nanojudge/nanojudge

⭐ 30 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/nanojudge/nanojudge) · [官网](https://nanojudge.ai/) · 个人维护 · 中文 README

**用 LLM 作评委按自定义标准对任意列表进行量化排序的 CLI 工具**

以 CLI 与 Rust 库形式提供的通用排序引擎：用户给出评判标准与条目列表，工具将任务拆解为大量两两比较的小请求交由 LLM 评委完成，用自适应配对决定下一步比较对象，并以 Bradley-Terry 统计合并胜负结果，输出带 95% 置信区间的得分排名。支持位置偏差测量与自动校正、多评委面板按权重分配、logprobs 置信读取、判定结果 JSONL 保存与复用、top-heavy 集中策略与早停。面向需要在主观标准下批量排序条目的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两两比较 + Bradley-Terry 统计生成带 95% CI 的量化排名
- 自适应配对与 top-heavy 集中策略，支持 stop_confidence 早停
- 位置偏差测量与自动校正，支持 2-9 个条目的 lineup 评判
- 判定结果可保存为 JSONL 并复用/重算（score 命令无需调用端点）

## 适用场景

- 按主观标准（如更健康/更值得重看）给任意列表排序
- 作为搜索引擎第二阶段对初筛候选做重排
- 在 agent 系统中替代大上下文窗口的选项挑选
- 用 benchmark 命令测量端点吞吐、延迟与可靠性

## 场景标签

 · 领域:LLM 应用/排序与评测

## 证据(README 行号)

> L3: NanoJudge quantifies the relative strengths of arbitrary items under a criterion you define, using LLMs as judges. P
> L7: Works with any OpenAI-compatible API endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "nanojudge/nanojudge 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-27 30 → 2026-12-26 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e97d1fa2ce96` · [字段定义](../../DATASET.md)*
