# Blackwellboy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/Blackwellboy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2) · [官网](https://huggingface.co/BlackwellBoy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-EXL3-2.9bpw-TP2) · 个人维护

**在两台 DGX Spark 上本地部署 DeepSeek-V4.1-Flash 的配方**

BLACKFOLD 是一个 TP2 部署配方：在两台 GB10 节点上以张量并行方式运行 763B MoE 模型 DeepSeek-V4.1-Flash-1017，包含 TensorFold 引擎上的三个补丁、双 RoCE 网络轨道配置、部署脚本与逐 token 复现的测量工具（bf_lab.py、bf_preflight.sh）。权重通过门控 Hugging Face 仓库分发，README 同时记录部署中遇到的问题与对应修复。脚本、补丁与文档为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个引擎补丁使原生引擎与 Python 引擎验证轮数一致（300 轮）
- 双 RoCE 轨道配置，冷 prefill 从 93.8s 降至 62.0s（125K 上下文）
- 工具调用检查至 250K 上下文（32/32 通过，含 24 个 DSML 边界用例）
- bf_lab.py 按完整 token ID 记录并比对服务输出，同构建两次运行逐 token 一致

## 适用场景

- 在两台 DGX Spark/GB10 节点上本地运行 DeepSeek-V4.1-Flash
- 复现该部署的基准测量与质量结果
- 为 TensorFold 部署排查工具调用与提示缓存问题

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: This is the TP2 recipe: how to run BLACKFOLD on two GB10 nodes with TensorFold's native engine, the three engine
> L120: 1. **Engine patches** (patches/) on bertholomus/TensorFold `6366d2c` (they also apply to `629c524`):

## 星数曲线

```mermaid
xychart-beta
    title "Blackwellboy/DeepSeek-V4.1-Flash-1017-BLACKFOLD-TP2 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 62 --> 68
    line [63, 64, 65, 66, 65, 67, 66, 66]
```

2026-11-22 63 → 2026-12-21 66（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7d16f8163654` · [字段定义](../../DATASET.md)*
