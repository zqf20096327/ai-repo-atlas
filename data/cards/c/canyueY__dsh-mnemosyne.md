# canyueY/dsh-mnemosyne

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/canyueY/dsh-mnemosyne) · [官网](https://github.com/canyueY/dsh-mnemosyne) · 个人维护 · 中文 README

**为 AI Agent 提供可演化长期记忆的独立基础设施**

Mnemosyne 是面向 AI Agent 的模块化记忆基础设施，将经历转化为证据、组织成可追溯的记忆，并在新信息出现时更新与修正认知。仓库包含独立 Python Node（FastAPI 服务，REST/MCP 接口、SQLite 存储）与 DSH 插件适配层两部分，可独立运行也可接入 DeepSeek Harness 等 Agent 宿主。核心机制包括证据优先与事实/推断分离原则、记忆生命周期（Observation→Evidence→Memory→Review→Evolution）、图式演化（默认需确认写入）、三类反馈信号加权学习，以及与外部记忆库协作的权威模型与互操作层。结构发现与认知自演化属于 Roadmap，尚未交付。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆生命周期管理：Observation→Evidence→Candidate→Memory→Review→Evolution
- 证据优先与事实/推断分离，记忆更新可追溯，演化默认需确认后写入
- 反馈学习区分用户明确评价、行为结果与自我评估三类信号并加权
- 以权威层（Cognitive Authority Layer）方式通过适配器与外部记忆系统协作

## 适用场景

- 为长期运行的 Agent 提供可演化、可治理的持久记忆
- 让 Agent 记忆在反证出现时可修正且全程可追溯
- 作为个人认知权威层，与 Agent 自带记忆和其他记忆库并存协作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L20: Mnemosyne 是一个面向 AI Agent 的模块化记忆基础设施。
> L223: |核心实现|Node Host + Python FastAPI Service|
> L224: |接入方向|DSH、独立 Agent、外部应用|

## 星数曲线

```mermaid
xychart-beta
    title "canyueY/dsh-mnemosyne 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 28
    line [23, 25, 26, 27, 26, 27, 27]
```

2026-12-03 23 → 2027-01-02 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d55ac4bd6c69` · [字段定义](../../DATASET.md)*
