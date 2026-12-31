# Oathbreaker-AI/oathburn

⭐ 588 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**自动去除开源权重 LLM 拒答行为的无训练修改工具**

对本地可运行的语言模型做自动化的拒绝行为抑制与行为调整：以 ARA/abliteration 两种修改器配合 Optuna TPE 优化器，搜索在最小改动下移除目标行为的参数，默认 100 次试验，输出可保存/上传/评测的模型。内置减 slop、减谄媚、缩短回答等配置与可自写的 scorer 插件。需要 Python 3.11+ 与 PyTorch 2.6+，大规模模型需 GPU，或改用官方按 token 计费的托管 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需训练即可移除模型拒答/审查行为
- scorer 插件机制可自定优化目标（拒答率+KL 散度默认）
- 兼容 Heretic 的配置文件、插件与可复现模型
- 支持 dense/多模态/MoE/混合架构与 bnb_4bit 量化

## 适用场景

- 把本地开源模型改造成不拒答的 abliterated 版本
- 对模型行为做定向调整（减 slop/谄媚/缩短回答）
- 无 GPU 时通过 API 调用现成的 abliterated 模型
- 租用 GPU 按任务价格跑一次模型修改

## 场景标签

 · 领域:LLM 工具/模型后训练修改

## 证据(README 行号)

> L12: ### Automatic abliteration and refusal removal for language models
> L18: Oathburn is a maintained fork of Heretic,
> L123: Oathburn is free and runs on your own hardware, but a run needs a capable GPU,

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 74 --> 634
    line [120, 161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499, 512, 523, 527, 530, 537, 542, 550, 554, 560, 563, 568, 573, 579, 588]
```

2026-12-02 120 → 2026-12-31 588（+468）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f4ea4636b56f` · [字段定义](../../DATASET.md)*
