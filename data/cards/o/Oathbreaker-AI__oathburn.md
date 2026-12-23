# Oathbreaker-AI/oathburn

⭐ 550 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Oathbreaker-AI/oathburn) · [官网](https://oathbreaker.ai) · 组织维护

**自动去除开源权重 LLM 拒绝行为的本地工具**

Oathburn 是 Heretic 的维护分支，自动对语言模型做 abliteration 处理：无需训练，通过 ARA 或方向消融修改器结合 Optuna 的 TPE 优化器搜索参数，移除模型拒绝行为，也可通过配置降低冗词、谄媚、幽默或缩短回复。用户需自备 Python 3.10+ 与 PyTorch 2.6+ 环境运行，修改的是自己硬件上可运行的模型；无 GPU 时可通过维护方 Oathbreaker 的 OpenAI 兼容付费 API 调用已处理模型。支持 scorer 插件自定义优化目标，并可生成可复现模型清单。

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

- 无需训练的自动 abliteration，ARA 与方向消融两种修改器
- scorer 插件系统可自定义行为优化目标（拒绝率、KL 散度等）
- 可复现模型：9 KB manifest 重建逐字节一致的结果
- 与 Heretic 2.x 配置、插件、环境变量向后兼容

## 适用场景

- 在本地 GPU 上对 Hugging Face 开源模型做拒绝行为移除
- 按配置批量调整模型风格，如减少冗词或缩短回复
- 无需本地 GPU，直接调用已 abliterated 模型的托管 API
- 重建或收集社区已发布模型的复现清单

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L14: **Oathburn removes refusals and censorship from LLMs automatically**, and can steer
> L115: Oathburn is free and runs on your own hardware, but a run needs a capable GPU,
> L222: Oathburn combines a pluggable modifier (interface in

## 星数曲线

```mermaid
xychart-beta
    title "Oathbreaker-AI/oathburn 星数(近 21 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 39 --> 596
    line [85, 120, 161, 183, 205, 213, 302, 356, 394, 416, 449, 469, 482, 499, 512, 523, 527, 530, 537, 542, 550]
```

2026-11-30 85 → 2026-12-23 550（+465）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `588f0b1124fe` · [字段定义](../../DATASET.md)*
