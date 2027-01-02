# Anil-matcha/awesome-uncensored-coding-models

⭐ 19 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Anil-matcha/awesome-uncensored-coding-models) · [官网](https://muapi.ai/abliterated-llm-api) · 个人维护

**面向编码者的 Muapi 托管去限制模型清单与评测任务集**

收录 Muapi 托管、被社区标注为 uncensored/abliterated/derestricted 的编码模型 ID，记录 tool calling、Thinking、Vision 元数据与访问方式，并给出与 Codex CLI、Claude Code、OpenCode 对接的端点与协议。附带 tasks.jsonl 提示集与标准库实现的 API 评测 runner（未发布结果），以及评测记分规范。README 明确说明标签非标准化属性，模型未经实测排名，每次调用为计费 API 请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 Muapi 托管模型 ID 及工具调用/Thinking/Vision 元数据表
- Codex CLI、Claude Code、OpenCode 的对接端点与协议说明
- 覆盖 bug 修复、测试、重构、SQL 等的 tasks.jsonl 提示集与评测 runner（仅标准库）
- 可复用的编码任务简报模板与记分规范（SCORING.md）

## 适用场景

- 为编码 agent 挑选可接入的托管模型并验证端点
- 用固定任务集对比多个模型在编码任务上的表现与拒绝行为
- 接入前核实模型的 vision/tool calling 是否端到端可用

## 场景标签

`模型评测` `精选清单` · 领域:评测与运维

## 证据(README 行号)

> L5: A curated directory of language models people use or evaluate for programming, software maintenance, and coding-agen
> L125: This repository contains a small prompt set and a runner for comparing individual model responses. **No model resu

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/awesome-uncensored-coding-models 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-21", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 20
    line [14, 15, 17, 18, 19, 19]
```

2026-12-04 14 → 2027-01-02 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `56b0d0ddf8da` · [字段定义](../../DATASET.md)*
