# darshankabariya/zkvm-inference

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/darshankabariya/zkvm-inference) · 个人维护

**研究者：在通用 zkVM 中为 LLM 推理生成可验证证明**

研究性代码仓库，实现可验证推理：将语言模型作为普通程序运行在通用 zkVM（SP1）中，为指定模型对指定 prompt 的回复生成约 1.3 MB 证明，验证方在无 GPU 的笔记本上可在 1 秒内核验。目前仅 GPT-2 124M 与 Gemma 3 270M 两个整数版模型完成端到端证明，证明成本为服务成本的 80,200x–111,000x，明确声明无安全性结论。机制上不逐乘加计算矩阵积，而是由宿主计算结果作 hint，zkVM 内程序用 Freivalds 变换抽查校验。仓库提供真实证明的本地验证脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型作为普通程序运行在通用 zkVM 中，新模型即新程序而非新证明器
- 宿主计算矩阵积作 hint，程序内以 Freivalds 变换校验，减少 zkVM 循环
- release v0.1.0 附带两份真实证明，脚本可本地核验并测试篡改拒绝
- 公开四阶段路线图与逐次证明记录（RESULTS.md）

## 适用场景

- 在笔记本上核验发布的 LLM 推理证明文件
- 研究通用 zkVM 证明神经网络推理的成本与方法
- 为仓库添加第三种模型架构或复核已测数据

## 场景标签

 · 领域:AI 基础设施/密码学与可验证计算

## 证据(README 行号)

> L3: zkvm-inference is a tool for verifiable inference: it proves that a language model gave this reply to this
> L5: zkVM, so the aim is one tool for any model rather than one prover per model. Two models are proved end to end so
> L51: Here the model is just a program, and an unchanged zkVM, SP1, proves it.

## 星数曲线

```mermaid
xychart-beta
    title "darshankabariya/zkvm-inference 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-10 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b0387225e650` · [字段定义](../../DATASET.md)*
