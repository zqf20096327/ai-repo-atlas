# Oathbreaker-AI/oathburn

⭐ 591 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**无训练自动去除 LLM 拒答行为的 abliteration 工具**

自动化对开源权重语言模型做 abliteration：以 ARA/abliteration 修改器配合基于 Optuna 的 TPE 优化器，在 100 轮试验中搜索移除拒答等目标行为、同时以 KL 散度约束改动最小的参数修改，无需训练。除默认去拒答外，可经配置文件或自写 scorer 插件调整 slop、谄媚、幽默、回复长度等行为。支持多数稠密、多模态、MoE 与混合架构模型，提供 4-bit 量化选项。是 Heretic 2.x 的维护分支，兼容其配置、插件与可复现模型，维护者另提供托管 API 与按任务计费的云 GPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无训练移除拒答/审查，可经 scorer 插件自定义优化目标（拒答率+KL 散度）
- Heretic 2.x 替代品：配置文件、HERETIC_ 环境变量、第三方插件与检查点均兼容
- 支持稠密/多模态/MoE/混合架构，bnb_4bit 量化降低内存需求
- 维护者提供 OpenAI 兼容托管 API 与按任务计费的 Oathbreaker Cloud GPU 服务

## 适用场景

- 在本地 GPU 或 CPU 上生成自己模型的 abliterated 版本
- 复现或继续 Heretic 时代已发布的可复现模型与运行
- 通过托管 API 直接调用 abliterated 模型或用云端 GPU 跑修改任务
- 编写 scorer 插件来抑制谄媚、缩短回复等自定义行为调整

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: **Oathburn removes refusals and censorship from LLMs automatically**, and can steer
> L18: Oathburn is a maintained fork of Heretic,
> L123: Oathburn is free and runs on your own hardware, but a run needs a capable GPU,

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 634
    line [161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499, 512, 523, 527, 530, 537, 542, 550, 554, 560, 563, 568, 573, 579, 588, 591]
```

2026-12-03 161 → 2027-01-01 591（+430）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `41d5f9a46010` · [字段定义](../../DATASET.md)*
