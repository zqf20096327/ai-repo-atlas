# InternLM/EMemBench

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/InternLM/EMemBench) · 组织维护

**面向 VLM Agent 的情景记忆交互式基准评测框架**

EMemBench 是一个程序化基准框架，用于评测交互式 Agent 的情景记忆。它不使用固定 QA 集，而是从 Agent 自身的交互轨迹生成问题，并基于底层游戏信号计算可验证的标准答案。支持 Jericho 文字互动小说与 Crafter 视觉生存两类环境，提供「运行→记录→生成 QA→作答→评分」端到端流水线，通过 QHC 前缀窗口控制证据范围。提供者需配置 OpenAI 兼容 API，许可证限研究用途、禁止商用。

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

- 轨迹条件化 QA：问题源自 Agent 自身交互轨迹
- 基于游戏信号的程序化可验证标准答案
- QHC 前缀窗口控制，降低回合长度差异干扰
- 文字（Jericho）与视觉（Crafter）双环境流水线

## 适用场景

- 评测 VLM Agent 的情景记忆能力
- 对 Agent 交互日志生成可验证问答集
- 在 Jericho/Crafter 环境中批量跑评测实验

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: EMemBench is a **programmatic benchmark framework** for evaluating **episodic (experience-grounded) memory** in int
> L24: > EMemBench is not a single fixed dataset. It is a **benchmark generator + evaluation harness**: run an agent → log

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/EMemBench 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d5aa82255c55` · [字段定义](../../DATASET.md)*
