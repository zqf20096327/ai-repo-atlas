# milano011/M.I.K.A.---Research

⭐ 3 · Python · CC-BY-4.0 · 推送 2026-12-18 · [GitHub](https://github.com/milano011/M.I.K.A.---Research) · 个人维护

**在 8 GB GPU 上运行本地 LLM 的独立研究报告集**

以塞尔维亚语为主要语言的独立研究项目，记录在 RTX 3060 Ti（8 GB VRAM）上运行本地 LLM 的实验：涵盖 Gemma 4 26B 与 Qwen MoE 模型在 Ollama 与 llama.cpp 下的生成速度基准、CPU/GPU 负载分配、MTP draft 参数影响、CUDA 缓存与 mmap 的内存优化，以及 Whisper 同 GPU 共享显存与塞尔维亚语质量评估。已发布 5 项研究，每项标注测量条件与限制，失败实验也予公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 项已发布研究：MTP draft 关闭带来约 40% 生成速度提升、llama.cpp 与 Ollama 对比等可复现结果
- 完整研究环境披露（CPU/RAM/GPU/Proxmox LXC/Docker/驱动/CUDA 版本）
- 公开限制与失败实验，塞尔维亚语质量作为评估维度
- 双语发布：塞尔维亚语为主，英文版面向国际读者

## 适用场景

- 想在 8 GB 显存消费级 GPU 上跑 26B 级 MoE 模型的人查找已测配置与速度数据
- 比较 Ollama 与 llama.cpp 在同一硬件下的吞吐表现
- 评估 Qwen/Gemma 系列对塞尔维亚语的处理质量
- 参考 CUDA 缓存与 mmap 参数对启动时间与内存占用的影响数据

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L16: Nezavisni istraživački projekat posvećen lokalnoj veštačkoj inteligenciji, optimizaciji jezičkih modela na pristupa
> L50: ## Publikacije

## 星数曲线

```mermaid
xychart-beta
    title "milano011/M.I.K.A.---Research 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `243f89ece9ce` · [字段定义](../../DATASET.md)*
