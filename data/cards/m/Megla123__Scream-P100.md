# Megla123/Scream-P100

⭐ 85 · Cuda · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块二手 Tesla P100 上运行大 MoE 模型的自研推理引擎集**

在 2× Tesla P100 16 GB（无 NVLink、纯 PCIe）上服务大型 MoE 模型的推理引擎仓库：strata-split-2 移植 Strata 的分层切分引擎并配 P100 CUDA 内核；q4e 与 ink2 为从零编写的引擎（自有 CUDA 内核、GGUF 读取器），后者以 llama.cpp 作为库处理分词与图片编码。通过 MTP 草稿层与 prompt lookup 加速，默认精确路由，可选有损开关。提供 OpenAI 兼容 API、基准脚本与调参工具，MIT 许可，需 Linux 与 CUDA 12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零编写的 q4e 与 ink2 引擎（自有 CUDA 内核与 GGUF 读取器）
- MTP 草稿层加 prompt lookup 双草稿加速
- 无 NVLink/P2P，经 pinned host memory 跨卡交换计算结果
- 提供 tune/check.py 与 tune/tune.py 机器调参工具

## 适用场景

- 让退役的 Tesla P100 显卡继续跑大参数 MoE 模型推理
- 在旧卡上同时服务多个聊天会话
- 为 Pascal/sm_60 这类不再被主流引擎支持的硬件做本地 LLM 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L54: |**`q4e`** (`engine-q4e/`)|**Not a Strata fork.** We wrote it from scratch for Qwen4-35B-A3B and for serving severa
> L105: You need Linux, two Tesla P100 16 GB and CUDA 12 (requirements). Each `/data/...` below is any folder.
> L113: bash run.sh /data/qwen4-35b                      # OpenAI-compatible API on http://127.0.0.1:8080/v1 after about a

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3 --> 72
    line [8, 9, 12, 14, 17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67, 67]
```

2026-11-20 8 → 2026-12-08 67（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1cf755e2a5c5` · [字段定义](../../DATASET.md)*
