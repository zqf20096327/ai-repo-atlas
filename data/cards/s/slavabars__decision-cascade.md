# slavabars/decision-cascade

⭐ 122 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/slavabars/decision-cascade) · [官网](https://huggingface.co/slavabars/decision-cascade-packs) · 个人维护 · 中文 README

**本地决策引擎：类型化校准决策，仅在必要时升级到大模型**

本地运行的决策引擎，以「训练→校准→评估→部署」完整流程在自有硬件上运行。状态映射为特征后由决策头返回类型化、带概率的校准结果：Noul（是/否）、Choice（选项）、Score（数值），不生成文本。提供廉价→强模型的级联升级策略（按成本表计费升级）、温度缩放校准（ECE 从 0.144 降至 0.024）、SFT+RLCD 领域训练，以及 SystemOne /v1/systemone 协议、HTTP 服务、Python SDK 与 MCP 服务器。限制：未训练的 hash 编码器头无有效输出，有意义的结果需下载已发布 pack。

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

- 三类类型化决策头（Noul/Choice/Score），返回带校准概率的分布
- 廉价→强模型级联：11–18% 升级率换取 +3.4pp 提升，成本表按次计费
- 温度缩放校准与 ECE/Brier 内建度量及 CLI
- 本地 MCP 服务器与 HTTP+Python SDK 集成，数据不出机器

## 适用场景

- 为 agent 提供本地可校验的决策接口而非自由文本
- 在成本敏感场景控制何时调用更强的外部模型
- 用自己的 10–50 条标注数据构建领域决策 pack
- 游戏/模拟环境中训练何时深入搜索的策略头

## 场景标签

`模型网关` `微调` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L24: Instead of asking an LLM to generate an answer, the model **decides**: a state becomes features, and decision heads
> L22: A local, machine-native decision engine in the spirit of **Jev (TypeSafe AI)** — open source, running entirely on y

## 星数曲线

```mermaid
xychart-beta
    title "slavabars/decision-cascade 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 14 --> 135
    line [24, 125, 123, 122, 121, 122, 122]
```

2026-11-27 24 → 2026-12-26 122（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d48c70891f9a` · [字段定义](../../DATASET.md)*
