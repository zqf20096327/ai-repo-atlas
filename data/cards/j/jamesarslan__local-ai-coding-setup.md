# jamesarslan/local-ai-coding-setup

⭐ 22 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/jamesarslan/local-ai-coding-setup) · [官网](https://github.com/jamesarslan/pi20-bench) · 个人维护

**单张 RTX 5090 上本地编码模型与基准结果的复现配方库**

作者记录在单张 32 GB RTX 5090 上运行 Inkling-2-Mini 与 Qwen4 Pi-Agent v5.0 的设置与测量结果：包含固定的 DUNNO 引擎与 llama.cpp 配方、Pi/Oh My Pi 客户端配置、合并适配器（LoRA rank 8）的 SHA-256 校验、HARD-51 任务成绩与成对工具使用基准（BFCL v3）。附离线校验脚本 verify.py，可在无 GPU 环境用 Python 3.11+ 标准库复核已存证据；复现完整运行需 Linux/WSL2 与 NVIDIA Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 verify.py 离线复核脚本，仅依赖 Python 3.11+ 标准库即可核验记录
- 固定版本配方：DUNNO 1.0.x 引擎、Inkling 权重合并 SHA-256 校验、端口 8897/10540
- HARD-51（40/51）与 BFCL v3 成对对比数据及逐任务 CSV/JSON 输出
- Qwen4 Pi-Agent v5.0 适配器（约 25.87 MiB）单独以 Apache 2.0 分发

## 适用场景

- 在一块消费级 GPU 上复现本地编码模型的基准成绩
- 为本地 LLM 挑选日常编码用的权重与推理引擎配置
- 在无 GPU 机器上核查已发布的评测记录与工件哈希

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L3: I use a single 32 GB RTX 5090 for two kinds of work. With Inkling, I measured how often an agent could finish a codi
> L5: ## Choose a recipe
> L25: The check runs offline with Python 3.11+ and its standard library. It checks the Inkling task identities, grading r

## 星数曲线

```mermaid
xychart-beta
    title "jamesarslan/local-ai-coding-setup 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-22 22 → 2026-12-21 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ab0b7f41c881` · [字段定义](../../DATASET.md)*
