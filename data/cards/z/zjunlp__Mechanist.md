# zjunlp/Mechanist

⭐ 84 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/zjunlp/Mechanist) · [官网](http://mechanist.openkg.cn/) · 组织维护 · 中文 README

**面向研究者的 LLM 机制可解释性自动化研究 Agent**

Mechanist 是一个 Claude Code 插件，用于研究大模型内部机制。它把 32 种机制研究方法（11 个家族，附原始论文与代码模板）、11 份研究者经验笔记、约 1.4 万篇可解释性论文与 1.57 亿节点引用网络、以及跨模型咨询能力打包为 agent 可调用的资源，将研究问题转化为带可追溯证据链的科学结论。支持 Light Mode（模型自主规划）与 Pipeline Mode（四阶段固定流程，claim→experiment→verify→iteration），结果记录在 CLAIMS_LEDGER.md。模型咨询依赖任意 OpenAI 兼容 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 种机制研究方法与 11 份研究者实战经验笔记，作为 agent 可调用能力
- 约 14,000 篇可解释性论文与 1.57 亿节点跨学科引用网络检索
- Pipeline Mode 四阶段子 agent 流程，Claim Ledger 记录假设到结论全过程
- Light Mode 不预设流程，由基础模型自主规划研究路线

## 适用场景

- 用自然语言提交关于神经网络内部机制的研究问题并自动开展实验
- 复现机制可解释性方向的论文结论
- 检索可解释性论文或梳理某一研究方向的演化历史
- 读取只含权重与激活的开源模型，探测其是否被植入后门

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L35: **Mechanist** is a Claude Code plugin for studying the internal mechanisms of large models. It gives agents direct 

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/Mechanist 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-18", "2026-12-20"]
    y-axis "stars" 81 --> 85
    line [82, 83, 84, 84]
```

2026-11-21 82 → 2026-12-20 84（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c59fb3a668bc` · [字段定义](../../DATASET.md)*
