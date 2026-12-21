# Megla123/Scream-P100

⭐ 143 · Cuda · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Megla123/Scream-P100) · 个人维护

**在两块退役 Tesla P100 上运行大型 MoE 模型的自研推理引擎集**

针对 2×Tesla P100 16GB（sm_60、无 NVLink、纯 PCIe）环境打包的一组 LLM 推理引擎与运行指南：自研 q4e、ink2、hy4 引擎及 Strata 分层引擎的 P100 移植版，支持 Qwen4-35B-A3B、Inkling 2 Mini、Flash-Next 125B 等模型的本地推理，提供 MTP 草稿与 prompt lookup 双草稿、多聊天并发批处理、图片读取、最高 768k 上下文，经 Strata v0.2.9 服务器暴露 OpenAI 兼容 API。附带 setup.sh/tune 调优脚本与逐模型详细文档。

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

- q4e 引擎支持单聊天与四聊天并发两种配置，数字按位一致
- MTP 草稿层加 prompt lookup（最多 15 token）的草稿机制
- 专家权重不进 VRAM 时经 PCIe 从 RAM 流式读取
- 提供 tune/check.py 与 tune/tune.py 测量本机瓶颈与开关

## 适用场景

- 用两块旧 Tesla P100 在本地跑 35B–145B 的 MoE 模型
- 在一台推理机上同时服务多个聊天或编码代理会话
- 在 sm_60 老卡上复现或调优这套引擎配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Scream P100 on two Tesla P100 16 GB: Qwen4-35B-A3B on q4e, our own engine, at 155.7 tok/s writing, 300-312 on code e
> L60: |**`q4e`** (`engine-q4e/`)|**Not a Strata fork.** We wrote it from scratch for Qwen4-35B-A3B, for one conversation 
> L144: You need Linux, two Tesla P100 16 GB and CUDA 12 (requirements). Each `/data/...` below is any folder.

## 星数曲线

```mermaid
xychart-beta
    title "Megla123/Scream-P100 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 156
    line [12, 14, 17, 23, 25, 30, 31, 32, 36, 37, 39, 47, 67, 85, 97, 105, 109, 114, 116, 118, 124, 134, 138, 141, 143]
```

2026-11-22 12 → 2026-12-21 143（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0fbe0c803d76` · [字段定义](../../DATASET.md)*
