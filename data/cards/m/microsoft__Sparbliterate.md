# microsoft/Sparbliterate

⭐ 13 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/Sparbliterate) · 组织维护

**对开源权重 LLM 做免训练稀疏编辑以移除拒绝行为的工具包**

面向开放权重语言模型的拒绝行为移除工具：通过稀疏权重列编辑实现，无需梯度训练，源检查点保持只读。流程为测量拒绝相关方向、选取沿该方向写入的权重列、仅修改这些列的方向对齐分量；内置 Automatic 配方在开发数据上评估候选、检查良性效用，通过后导出为标准 Hugging Face 检查点。支持 Linux + NVIDIA CUDA GPU，限定若干稠密 Llama/Mistral/Qwen/OLMo3/Gemma4 架构；不支持量化与 MoE 检查点，效用指标并非在所有情况下保持不变。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免训练的稀疏列编辑，改动存储值比例 0.08-0.95%
- Automatic 配方自动评估候选并通过良性效用门控，无合格候选则不产出检查点
- 导出为标准 Hugging Face 检查点，保持模型架构与检查点格式
- CLI 提供 inspect/doctor/plan/resume/status/export 等运行管理命令

## 适用场景

- 研究场景下分析开放权重模型的拒绝机制与安全防护
- 对自有部署的模型做拒绝行为移除后自行评估
- 在基准测试中复现论文的拒绝移除对比实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: Sparbliteration removes refusal behavior from open-weight language models
> L67: Sparbliteration runs on Linux with an NVIDIA CUDA GPU. Native Windows and
> L135: The toolkit supports selected dense Llama, Mistral, Qwen, OLMo3, and Gemma4

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Sparbliterate 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-21 10 → 2026-12-26 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `51b644ad7df3` · [字段定义](../../DATASET.md)*
