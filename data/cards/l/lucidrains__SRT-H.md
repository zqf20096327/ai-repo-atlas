# lucidrains/SRT-H

⭐ 30 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lucidrains/SRT-H) · 个人维护

**SRT-H 手术机器人分层策略架构的 PyTorch 实现**

实现 Stanford / Johns Hopkins 提出的 SRT-H 模型架构（语言条件模仿学习的分层自主手术框架）。代码支持 value expert、连续优势分位数条件化与 test-time QGF 采样两行调用；附带 FlowDAgger UI（srt-dagger CLI，可接任意 Gymnasium 环境）、5 个玩具腹腔镜手术模拟环境（含 CPU 多视角渲染器）用于端到端测试，以及基于 MuJoCo Warp 与 Metal GPU XPBD 物理的稀疏奖励缝合/打结训练脚本。README 标注为 wip。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两行代码调用 value expert、优势分位数条件化与 test-time QGF
- srt-dagger CLI 支持 FlowDAgger 并可接任意 Gymnasium 环境
- 5 个玩具手术模拟环境（胆囊切除/阑尾切除/疝修补/缝合）带 CPU 多视角渲染器
- 纯二值稀疏奖励下的双臂缝合与打结训练脚本（SGS + x-ppo + MuJoCo Warp）

## 适用场景

- 复现或研究 SRT-H 手术机器人模仿学习策略
- 在自定义 Gymnasium 环境上运行 FlowDAgger 人机协同适配
- 用模拟手术环境做分层策略的端到端 sanity 测试
- 研究稀疏奖励下的双臂灵巧操作技能学习

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of the model architecture for SRT-H out of Stanford / Johns Hopkins
> L7: With `has_value_expert = True`, continuous advantage quantile conditioning and test-time QGF take two lines:
> L32: Toy Nim mockup environments (`cholecystectomy`, `appendectomy`, `inguinal_hernia`, `ventral_hernia`, `suturing`) wi

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/SRT-H 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-30 30 → 2026-12-29 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c734b7cac6a6` · [字段定义](../../DATASET.md)*
