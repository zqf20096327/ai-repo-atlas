# nanojudge/nanojudge

⭐ 29 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/nanojudge/nanojudge) · [官网](https://nanojudge.ai/) · 个人维护

**用 LLM 作裁判对任意列表按自定义标准打分排序的 CLI 工具**

NanoJudge 是一个 Rust 编写的排序引擎：用户给出评判标准（如"哪个更健康"）与任意长度的条目列表，工具将其拆解为大量两两对比的小提示词，按自适应配对策略选择 matchup，用 Bradley-Terry 统计合成带置信区间的排名，并自动校正位置偏差。支持任意 OpenAI 兼容 API 端点与多裁判面板配置，提供 Rust 库形态与合成基准评测框架。安装方式为下载预编译二进制或从源码 cargo 编译。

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

- 自适应两两对比 + Bradley-Terry 统计合成排名，输出带 95% 置信区间
- 自动测量并校正 LLM 裁判的位置偏差
- 支持多裁判面板加权、logprobs 置信读取、判断结果 JSONL 保存与复用
- Cargo workspace 三个 crate：纯计算引擎、CLI/库、基准测试 harness

## 适用场景

- 按主观标准（如"哪个更适合重看"）给候选列表排序
- 作为搜索引擎第二阶段对召回结果做重排
- Agent 系统中在 100+ 候选项间做低成本决策
- 用小模型评测端点的吞吐、延迟与可靠性基准

## 场景标签

`模型评测` `语义搜索` · 领域:评测与运维

## 证据(README 行号)

> L3: NanoJudge quantifies the relative strengths of arbitrary items under a criterion you define, using LLMs as judges. P
> L7: Works with any OpenAI-compatible API endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "nanojudge/nanojudge 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 28 --> 31
    line [30, 29, 29]
```

2026-12-03 30 → 2027-01-01 29（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4ed9e7132395` · [字段定义](../../DATASET.md)*
