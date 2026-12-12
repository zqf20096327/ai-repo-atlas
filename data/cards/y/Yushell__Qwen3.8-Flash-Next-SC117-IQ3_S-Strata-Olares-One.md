# Yushell/Qwen3.8-Flash-Next-SC117-IQ3_S-Strata-Olares-One

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/Yushell/Qwen3.8-Flash-Next-SC117-IQ3_S-Strata-Olares-One) · 个人维护

**在 Olares One 单机 24GB 显卡上本地部署 125B Qwen 模型的服务配置方案**

一份面向 Qwen3.8-Flash-Next（125B MoE）的服务化配方：在单台 Olares One（RTX 5090 Laptop、24 GB VRAM、91 GB RAM）上，用 Strata 引擎以 IQ3_S 量化格式提供 262,144 token 上下文、int8 KV、MTP 投机解码、视觉能力与 OpenAI 兼容 API。仓库不含权重（79 GB），提供 systemd 用户单元、监督器（含就绪检查与 GPU 上限控制）、会话缓存调优参数与实测数据。前提为 sm_120 卡、CUDA 13.0、约 90 GB 系统内存及已安装的 Strata。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级专家拆分：VRAM 热集 + RAM 全量专家 + SSD PLE 表
- systemd 用户单元与监督器，负责就绪检查、VRAM 检查与 GPU 上限
- 会话缓存配置：4 槽位避免短请求逐出长对话，含实测对比表
- 附流量分析、缓存填充、解码测试等脚本与实测记录

## 适用场景

- 在单台 24GB 显卡设备上本地运行超大 MoE 模型
- 为长对话 agent 工作负载调优本地推理缓存
- 按实测数据选择合适的量化方案（IQ3_S/IQ3_XXS/NVFP4）

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A serving recipe for **Qwen3.8-Flash-Next** (125B MoE, 3B active) on a single **Olares One** (RTX 5090 Laptop, 24 GB
> L67: Prerequisites: a 24 GB sm_120 card with ~90 GB of system RAM, CUDA 13.0, a Python venv for Strata, and Strata insta

## 星数曲线

```mermaid
xychart-beta
    title "Yushell/Qwen3.8-Flash-Next-SC117-IQ3_S-Strata-Olares-One 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8f40d0c9b924` · [字段定义](../../DATASET.md)*
