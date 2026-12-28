# jarojarojaro-jaro/enigma-labz

⭐ 29 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jarojarojaro-jaro/enigma-labz) · 个人维护

**RX 7900 XTX 单卡本地 LLM 搭建方案与实测数据集**

针对单块 AMD Radeon RX 7900 XTX（24 GB、Linux）整理的本地 LLM 运行配置集：每个模型目录包含构建方式、权重下载、启动器与原始测量数据，量化代码/散文生成速度、长提示读取速度、上下文窗口与峰值显存。基于 Citri、llama.cpp、Project Maya 等推理引擎定制构建，脚本与补丁以 MIT 许可发布，模型与引擎沿用各自许可。测试条件注明单用户、T=0、英文。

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

- 4 个模型在单卡 RX 7900 XTX 上的速度/显存/上下文实测表
- 每个目录含构建、权重下载、启动器与原始测量数据
- 基于 Citri、llama.cpp、Project Maya 的定制推理构建
- 脚本与补丁 MIT 许可

## 适用场景

- 在 7900 XTX 上复现快速的本地 LLM 推理环境
- 对比不同量化模型在该 GPU 上的吞吐与显存占用
- 为代码生成或长上下文阅读挑选合适模型配置

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # Enigma LABZ: fast local LLM setups for the Radeon RX 7900 XTX
> L3: Our best setup for each model on one stock **RX 7900 XTX · 24 GB · Linux**. No overclock, no power tuning. Each fold
> L25: Custom inference setups by **Enigma LABZ**, built on Citri by Kazuho Oku (Qwen4, Glimmer), llama.cpp (Qwen3.8) and 

## 星数曲线

```mermaid
xychart-beta
    title "jarojarojaro-jaro/enigma-labz 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 17 --> 30
    line [18, 20, 29]
```

2026-12-25 18 → 2026-12-28 29（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `63d3c22015e3` · [字段定义](../../DATASET.md)*
