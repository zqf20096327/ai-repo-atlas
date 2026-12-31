# jamesarslan/local-ai-coding-setup

⭐ 22 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jamesarslan/local-ai-coding-setup) · [官网](https://jamesarslan.com/rtx-5090-local-agents) · 个人维护

**单卡 RTX 5090 本地编码模型与工具调用的实测记录与复现配方**

作者对同一台 32 GB RTX 5090 上五个模型家族的 488 项本地编码评测记录：包括 Muse-Glimmer 与 Pi-Agent、Qwen4 Pi-Agent v5.0 适配器（BFCL v3 七个分片错误从 443 降至 203）、Inkling-2-Mini 在 SWE-bench Pro V2 HARD-51 上 40/51 的完整运行数据，以及逐任务的 CSV/JSON 结果、离线核验脚本、固定版本下载与 Docker 复现配方。所有比较为作者自测结果，注明不在官方榜单内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 488 项本地编码评测的逐任务结果与离线核验脚本（verify.py）
- Qwen4 Pi-Agent v5.0 适配器与配对基准数据，Apache 2.0 单独分发
- HARD-51 40/51 运行的完整配置：DUNNO 1.0.2、mini-SWE-agent 2.4.6、300 秒命令预算
- 按目标组织的复现配方表：并发、Vulkan、Mac SSH、混合内存等场景

## 适用场景

- 在单张消费级 GPU 上复现本地编码 agent 的评测流程
- 为工具调用场景挑选本地模型与适配器组合提供数据参考
- 按自己的硬件（Vulkan/Mac/混合内存）查找对应服务配方

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L3: Muse-Glimmer leads this 488-item local study
> L5: I tested five model families on the same 32 GB RTX 5090. **Muse-Glimmer 1.5 30B with Pi-Agent v4** is my daily choic
> L40: **Inkling-2-Mini-Derisked solved 40 of 51 tasks (78.43%) on SWE-bench Pro V2 HARD-51** on my 32 GB RTX 5090. I used

## 星数曲线

```mermaid
xychart-beta
    title "jamesarslan/local-ai-coding-setup 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-01 22 → 2026-12-31 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `3a8bda899f3b` · [字段定义](../../DATASET.md)*
