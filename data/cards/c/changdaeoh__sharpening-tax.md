# changdaeoh/sharpening-tax

⭐ 37 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/changdaeoh/sharpening-tax) · [官网](https://changdaeoh.github.io/sharpening-tax/) · 组织维护

**ICLR 2027 论文官方代码：度量 RL 后训练的 Sharpening Tax**

ICLR 2027 论文《Sharpening Tax in Post-Training》的官方代码库。研究 RL 后训练是否为语言模型 agent 带来新能力：对比 14 个开源 base/post-trained 检查点对，在 BFCL v4 多轮、WebShop、ACEBench 三个基准上每任务 128 次 rollout。提供 Sharpening Tax 诊断指标、PTGS（后验温度组采样）控制器、base 模型文本 harness 与基准 rollout 运行器。README 声明这是最小示例而非完整复现包，基准环境与 RL 训练基础设施需用户自行搭建；指标与 PTGS 可在 CPU 上用 numpy 运行。许可证为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sharpening Tax 诊断指标：度量后训练损失的测试时扩展性，可从少量 rollout 估计
- PTGS：按 prompt 难度的贝叶斯估计设定 rollout 温度
- base 模型文本 harness 及 BFCL/WebShop/ACEBench 的 rollout 运行器
- 42 个模型-基准案例的示例结果数据（14 对×3 基准×128 rollout）

## 适用场景

- 复现论文中的 Sharpening Tax 计算并分析自己的模型对
- 在自己的 RL 训练器中加入 PTGS 温度控制
- 研究 base 模型与 post-trained 模型在 agent 基准上的 pass@k 差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19:  ICLR 2027
> L48: This repository provides minimal working examples for understanding the project; it is not a

## 星数曲线

```mermaid
xychart-beta
    title "changdaeoh/sharpening-tax 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-11-20 35 → 2026-12-19 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2e3d587e8e0c` · [字段定义](../../DATASET.md)*
