# zjunlp/Mechanist

⭐ 83 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/zjunlp/Mechanist) · [官网](http://mechanist.openkg.cn/) · 组织维护 · 中文 README

**科研人员的 LLM 机制可解释性自主研究 Agent**

Mechanist 将关于大语言模型内部机制的研究问题转化为带证据的研究发现：以 Claude Code 插件形式分发，无需克隆仓库，在用户本机与 GPU 上执行实验。流程由编排器调度四个子 Agent 阶段——文献检索（14k 论文语料库与 157M 节点引用图）、假设生成、实验代码生成执行、跨模型/数据集/方法的鲁棒性验证，外加最多 6 轮外部模型评审迭代；全程用 Claim Ledger 记录每条论断从假设到最终判定的过程。安装需先装 Claude Code CLI 与 uv，并配置一个非 Claude 系的外部评审模型（默认 GPT-5.4）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段自主研究流水线：claim → experiment → verify → iteration，各阶段以独立子 Agent 运行
- Claim Ledger 追踪每条论断从假设到最终判定的完整过程
- 外部评审模型交叉验证（要求非 Claude 系模型），避免同一模型自评
- 提供 Mechanist-Light 变体：不预设固定流程，提供 32 种机制研究方法与文献检索资源

## 适用场景

- 探索大模型某行为的内部机制归因
- 按原设定复现已发表的机制可解释性论文
- 验证尚无文献确认的猜想现象
- 检索机制可解释性领域的文献与发展脉络

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  Autonomous Research Agent for LLM Mechanistic Interpretability
> L37: **Mechanist** converts a research question about the internal mechanisms of large language models into **evidence-b
> L39: **Mechanist ships as a Claude Code plugin** — no repository clone required. Install it in minutes, hand it a resear

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/Mechanist 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-16", "2026-11-18", "2026-12-03", "2026-12-04"]
    y-axis "stars" 77 --> 84
    line [78, 79, 81, 82, 83, 83]
```

2026-11-01 78 → 2026-12-04 83（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3200c922fc13` · [字段定义](../../DATASET.md)*
