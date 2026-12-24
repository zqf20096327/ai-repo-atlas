# rasidi3112/helios

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/rasidi3112/helios) · 个人维护

**基于 MCP 的可审计知识合成平台：引用可核验的答案**

Helios Collective 是一个构建在 Model Context Protocol 上的知识合成平台：针对地点类问题规划研究问题，经 MCP 网关调用 geo、climate、scholarly 等工具服务器，将发现记录为带引用的声明，存入事件溯源的版本化世界模型。每条声明经引用核验器检查（数字、月份、引文、DOI 等），可选辩论机制让正反双方论证并给出 accepted/contested/needs_review 判定，支持泰语本地化简报，全部步骤落入哈希链式溯源账本，可运行 audit 命令复核。模型调用（Claude、OpenAI 兼容）为可选，含预算记账。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 哈希链式溯源账本，每次模型/工具调用、提交均可通过 helios_prov verify 审计
- MCP 网关：服务器发现、描述符钉定、签名授权、JSON-Schema 校验与预算记账
- 引用核验器逐项检查声明中的数字、引文、DOI 与来源，辩论输出三分判定
- 泰语（th-TH）简报本地化，每个句子对照英文原文核验

## 适用场景

- 对地点气候/学术问题生成每条结论可溯源的简报
- 需要审计 AI 回答依据的研究与合规场景
- 将同一组声明生成面向农民的泰语版本简报

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L12: An MCP-based platform for auditable, localized, cross-domain knowledge synthesis.
> L14: Ask a question about a place, for example "When is the rainy season in Khon Kaen?". Helios plans research questions
> L30: - **MCP gateway.** It handles server discovery, descriptor pinning, signed per-run grants, JSON-Schema validation a

## 星数曲线

```mermaid
xychart-beta
    title "rasidi3112/helios 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 5 --> 13
    line [6, 8, 9, 10, 11, 12, 12]
```

2026-11-30 6 → 2026-12-24 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a6119f3bebc2` · [字段定义](../../DATASET.md)*
