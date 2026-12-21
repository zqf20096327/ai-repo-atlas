# aktor-lab/Qwen4-Basalt-NVFP4

⭐ 77 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/aktor-lab/Qwen4-Basalt-NVFP4) · [官网](https://aktorlab.com) · 个人维护

**在 Blackwell GPU 本地运行 Qwen4-35B-A3B NVFP4 的配方与配置**

提供 Qwen4-35B-A3B NVFP4 模型在 Basalt 引擎上的本地部署配方：以单个 46.2 GB 的 .basalt 打包文件分发（NVFP4 专家 + Q6_K 稠密部分 + 内置 dflash2-nvfp4），附带固定 commit 的 basalt 构建。install.sh 检测 GPU、检查磁盘并下载校验权重包，start.sh 启动本地 OpenAI 兼容服务（127.0.0.1:8080/v1）。针对 16 GB 至 96 GB 消费卡、工作站与 DGX Spark 提供五个硬件档位的 pin 与逐负载速度表，附 aktor-verify 本地校验工具。仅支持 NVIDIA Blackwell（sm_120/sm_121）+ CUDA 13.0+，不支持 Pre-Blackwell GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 .basalt 分发，含权重与 drafter，无需转换
- 五个硬件档位 pin，逐负载（prose/code/conv）速度表
- aktor-verify 本地离线校验并生成 SHA-256 收据
- 面向 coding agent 的机器可读 pin（ENGINE_PIN.json/AGENTS.md）

## 适用场景

- 在 RTX 50 系/PRO 6000 本地跑量化 Qwen4 模型
- 为 DGX Spark 获取已验证的 NVFP4 部署配置
- 用 coding agent 自动完成模型部署与验证流程

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: # Qwen4-35B-A3B NVFP4 on Basalt
> L16: Run **Qwen4-35B-A3B NVFP4** locally on **NVIDIA Blackwell (`sm_120` / `sm_121`)** — from 16 GB (`RTX 5060 Ti`, `507
> L30: ./tools/start.sh --tier <tier> --basalt-bin ./basalt/bin/basalt --model ./weights/Qwen4-35B-A3B-NVFP4.basalt

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-Basalt-NVFP4 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 30 --> 81
    line [34, 45, 48, 55, 60, 66, 71, 74, 76, 77, 77]
```

2026-12-06 34 → 2026-12-21 77（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9d13a4f3a5b1` · [字段定义](../../DATASET.md)*
