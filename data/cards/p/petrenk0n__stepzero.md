# petrenk0n/stepzero

⭐ 48 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/petrenk0n/stepzero) · 个人维护

**在自己 GPU 上训练小型 LLM 来学习 LLM 训练原理的本地实验室**

PyTorch 小型代码库（decoder-only Transformer、预训练脚本、AdamW 与 Muon 两种优化器）配系列课程与本地 dashboard：在 dashboard 中启动训练 run、实时查看 loss、梯度范数、吞吐与显存，并叠加对比不同配置的实验。面向无 ML 背景但想通过“改一件事看结果”理解 LLM 训练的学习者，可自行操作或交给读取 AGENTS.md 的编码 agent 代为安装与教学。当前含 7 节课程，dashboard 无认证，仅限本机或私有网络使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 小型 PyTorch 训练代码库：RMSNorm、QK-Norm、RoPE、GQA、KV cache 等现代组件
- 本地 dashboard 启动训练 run 并实时流式查看指标、样本与日志
- 7 节交互课程，含可运行实验卡片与消融对比
- AGENTS.md 支持由编码 agent 代为配置环境与讲解课程

## 适用场景

- 在自己的 GPU 上动手训练小模型，理解 LLM 训练的每一步
- 对比不同优化器（AdamW vs Muon）对 loss 曲线的影响
- 在远程/租用 GPU 机器上通过 Tailscale 或 SSH 端口转发查看训练
- 用 Monitor 在自己的 PyTorch 脚本中记录 run 并在 dashboard 中查看

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L1: StepZero: learn how LLMs are trained by training small ones on your own GPU
> L4: script, and two optimizers), a set of lessons that walk through the code, and a local
> L16: and watching what happens. You don't need an ML background. Lessons define each term the

## 星数曲线

```mermaid
xychart-beta
    title "petrenk0n/stepzero 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4 --> 52
    line [8, 25, 38, 39, 42, 44, 46, 47, 48, 48]
```

2026-12-07 8 → 2026-12-18 48（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f19e8ce7b190` · [字段定义](../../DATASET.md)*
