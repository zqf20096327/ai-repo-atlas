# Oathbreaker-AI/oathburn

⭐ 523 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**为开发者自动去除开源权重 LLM 拒答行为的工具**

Oathburn 是 Heretic 的维护分支，对本地可运行的语言模型做免训练的行为修改：默认抑制拒答与审查，也可通过内置配置减少冗词、谄媚、幽默或缩短回答，用户可编写 scorer 插件定义优化目标。机制为可插拔 modifier（ARA 与方向消融）加 Optuna TPE 优化器，默认 100 次试验并按拒答率与 KL 散度打分。支持多数稠密、多模态、MoE 与混合架构模型，提供量化选项降低内存需求，可生成带复现清单的模型卡并上传 Hugging Face。维护方同时提供按 token 计费的托管 API。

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

- 免训练自动消融：定位拒答相关参数并以 ARA/abliteration 修改模型
- scorer 插件机制支持自定义优化目标，可多分数共同优化
- 可复现模型：9 KB manifest 可按需逐字节重建模型
- 与 Heretic 2.x 配置、插件、环境变量向后兼容

## 适用场景

- 在自己的 GPU 上把开源模型加工为无拒答版本
- 通过配置减少模型冗词、谄媚或缩短回答
- 为公开的消融模型生成复现清单以便重建
- 无 GPU 时经托管 API 直接调用消融模型

## 场景标签

 · 领域:LLM 工具/模型后处理

## 证据(README 行号)

> L14: **Oathburn removes refusals and censorship from LLMs automatically**, and can steer
> L18: Oathburn is a maintained fork of Heretic,
> L40: Oathburn modifies any language model you can run on your own hardware.[^1]

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 43 --> 554
    line [85, 120, 161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499, 512]
```

2026-11-30 85 → 2026-12-17 512（+427）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fe6549a15b03` · [字段定义](../../DATASET.md)*
