# PluralisResearch/ProtocolNanoGPT

⭐ 14 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/PluralisResearch/ProtocolNanoGPT) · [官网](https://pluralis.ai/protocol-nanogpt/) · 组织维护

**面向科研与开发者的低带宽流水线并行 LLM 训练竞速赛**

Pluralis Research 发起的竞速赛仓库，改编自 modded-nanogpt：在单台 8×H100 上以每 GPU 一个流水线阶段、阶段间模拟 200 Mb/s 与 50 ms 延迟的 WAN 链路，训练 203M 参数 GPT 至 FineWeb 验证损失 3.276，按 T=总步数×稳态步时计分。参赛者可改架构、优化器、流水线调度与通信压缩；数据、批量、参数预算与网络条件固定，冻结代码不可编辑。提供 uv 与 Docker 两种运行方式，赛后提交以 MIT 许可公开，获奖结果在 NeurIPS 2026 CODEC-FM 工作坊公布并设 1.8 万美元奖金。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模拟 WAN 链路的流水线并行训练基准（203M 参数，目标损失 3.276）
- loss run + timing run 两段式计分：步数×稳态步时
- 允许自由改动架构、优化器、调度与通信策略，仅冻结模拟与数据加载代码
- Docker 固定环境用于可复现验证；赛后提交以 MIT 公开

## 适用场景

- 在低带宽广域网条件下实验流水线并行训练加速
- 参与竞速赛并提交优化后的训练脚本上榜
- 复现排行榜提交并在此基础上继续改进

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L19: Protocol NanoGPT is a speedrun competition for pipeline parallel LLM training over WAN links adapted from Keller Jo
> L21: This competition isolates a single aspect of Protocol Learning: speeding up pipeline parallel training over WAN lin

## 星数曲线

```mermaid
xychart-beta
    title "PluralisResearch/ProtocolNanoGPT 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-20 14 → 2026-12-26 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d677036652f7` · [字段定义](../../DATASET.md)*
