# jamesarslan/local-ai-coding-setup

⭐ 22 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/jamesarslan/local-ai-coding-setup) · [官网](https://github.com/jamesarslan/pi20-bench) · 个人维护

**单卡 RTX 5090 本地编码模型与代理的复现配方与实测结果库**

作者在同一块 32 GB RTX 5090 上对五个模型家族进行 488 项本地编码评测，并给出按目标选择的复现配方：Muse v4 LoRA 日常编码、Qwen4 Pi-Agent v5.0 工具调用、Inkling-2-Mini 在 SWE-bench Pro V2 HARD-51 上的 40/51 结果等。包含固定版本下载与合并脚本、DUNNO 引擎服务配置、Pi/OMP 客户端设置、逐项结果的 CSV/JSON 与离线核验脚本。复现需要 Linux/WSL2、NVIDIA Docker 支持与约 100 GB 空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按目标组织的复现配方表：日常编码、并发、工具分发、长上下文、仓库修复等
- HARD-51 逐任务评分数据（CSV/JSON）与离线报告
- 合并权重的 SHA-256 校验与固定版本清单
- `python -I -B verify.py` 离线核验记录

## 适用场景

- 在一块 RTX 5090 上复现本地编码模型的评测结果
- 为工具调用场景挑选并部署 Pi-Agent 类适配器
- 查询各配置在 BFCL v3、Pi20、HARD-51 上的逐项成绩

## 场景标签

`模型评测` `编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L1: # Local coding agents on one RTX 5090
> L5: I tested five model families on the same 32 GB RTX 5090. **Muse-Glimmer 1.5 30B with Pi-Agent v4** is my daily choic
> L69: |Reproduce the 40/51 setup|Derisked, DUNNO 1.0.2 and Max|Linux or WSL2, NVIDIA Docker support and space for the tas

## 星数曲线

```mermaid
xychart-beta
    title "jamesarslan/local-ai-coding-setup 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-24 22 → 2026-12-23 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `3810b5356b41` · [字段定义](../../DATASET.md)*
