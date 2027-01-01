# annatchijova/vigia-intent-analysis

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/annatchijova/vigia-intent-analysis) · [官网](https://annatchijova.github.io/vigia/vigia.html) · 个人维护

**面向 DFIR 取证调查者的 AI 辅助意图与证据分析环境**

定位为取证调查的全程伴随工具，面向专家证人、网络安全从业者与 DFIR 调查人员：agent 提出假设、驱动工具调用、叙述发现，并通过 Kassandra Protocol（基于 HMAC-SHA256 会话 nonce 的语义金丝雀）防御提示注入，用 Hallucination Guard 对照确定性引擎输出的授权事实集核验并删改 LLM 叙述。信号不足时输出 ABSTAIN 而非猜测。仓库处于重写早期阶段，部分能力是方向而非已交付；提供 MCP（22 个取证工具）与 FastAPI 封装两种接入方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Kassandra Protocol：SHA-256 证据哈希加秘密盐派生语义金丝雀，检测数据→指令边界越界
- Hallucination Guard：以 Decimal/Fraction 对照 AuthorizedFact 集，删除无依据的 LLM 断言
- 确定性核心可独立复现：按用例密封 bundle，提供四个取证哈希的逐位验证脚本
- MCP 接入（22 个取证工具）与 FastAPI 封装；Cronos MCP 以 SHA-256 哈希链记录 agent 轨迹

## 适用场景

- 对磁盘镜像与案件证据做语义、认识论与意图分析
- 为出庭专家证人生成可审计、可复现的取证分析记录
- 防御证据中植入的提示注入对分析 agent 的操纵
- 追踪 agent 调查路径中提出又放弃的假设与工具调用序列

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L43: An AI-assisted forensic *investigation companion*, end to end — for expert
> L47: design, the new VIGÍA puts it to work across the investigation itself:
> L111: - **Python-only agent, 0 LLM calls (Domain B)** — **158/162 (97.5%)**

## 星数曲线

```mermaid
xychart-beta
    title "annatchijova/vigia-intent-analysis 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0e5941795bb4` · [字段定义](../../DATASET.md)*
