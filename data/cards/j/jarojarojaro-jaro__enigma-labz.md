# jarojarojaro-jaro/enigma-labz

⭐ 18 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jarojarojaro-jaro/enigma-labz) · 个人维护

**AMD RX 7900 XTX 上四个本地 LLM 的实测配置集合**

Enigma LABZ 发布的单卡（RX 7900 XTX 24GB，Linux）本地 LLM 运行配置集合：覆盖 Qwen4 35B、Muse Glimmer 1.5 30B、Qwen3.8 27B、Inkling 2 Mini 四个模型，每个模型给出构建方法、权重下载、启动脚本与原始吞吐测量数据（代码/散文 tok/s、长上下文读取速度、峰值显存）。自研推理方案基于 Citri、llama.cpp 与 Project Maya 构建，脚本与补丁采用 MIT 许可，模型与引擎保留各自许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个模型在单张 RX 7900 XTX 上的完整实测配置与原始测量数据
- 每文件夹包含构建、权重下载、启动器与测量结果
- 最长上下文测试达 633,877 tokens（Inkling 2 Mini）
- 脚本与补丁 MIT 许可，模型与引擎各自保留许可

## 适用场景

- 在 RX 7900 XTX 上按实测数据选择并运行本地 LLM
- 复现单卡 24GB 环境下的高上下文本地推理设置
- 参考吞吐测量数据对比不同模型在代码/散文任务的表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # Enigma LABZ: fast local LLM setups for the Radeon RX 7900 XTX
> L3: Our best setup for each model on one stock **RX 7900 XTX · 24 GB · Linux**. No overclock, no power tuning. Each fold
> L25: Custom inference setups by **Enigma LABZ**, built on Citri by Kazuho Oku (Qwen4, Glimmer), llama.cpp (Qwen3.8) and 

## 星数曲线

```mermaid
xychart-beta
    title "jarojarojaro-jaro/enigma-labz 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-25 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `359fe94d84c5` · [字段定义](../../DATASET.md)*
