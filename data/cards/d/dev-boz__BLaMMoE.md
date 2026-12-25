# dev-boz/BLaMMoE

⭐ 16 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/dev-boz/BLaMMoE) · 个人维护

**让两个冻结 MoE 模型的专家通过潜空间翻译器互通的实验代码库**

研究性代码库：在两个各自可独立运行的冻结 MoE 模型之间，插入一个小的可训练潜空间翻译器（LaM），逐 token 读取一方 routed experts 的激活并写入另一方，实现双向信息传递；两模型权重保持冻结（30B 实验 4-bit 量化）。配套 leak 审计、wrong donor 对照、专家开关测试与双向聊天可视化。作者自述这是实验而非产品（L7），普通文本上的增益较小（每 token 约 0.02 bits）。环境用 uv/Python 3.11+ 安装，玩具实验可在 CPU 运行，30B 需两块 65GB GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 不重训任一模型，仅在 routed experts 激活间训练小型翻译器（~29k 至数百万参数）
- wrong donor 对照与 tokenizer 泄漏审计作为内置正确性检查
- 私有知识测试：两模型各持一半信息，联合可达约 21%（随机约 3.85%）
- 实时双向聊天可视化展示专家路由与潜空间桥接

## 适用场景

- 研究不同实验室、不同架构 MoE 模型间的内部知识共享
- 复现或扩展跨模型 expert 激活对齐实验
- 在教学/演示中观察 MoE 路由与跨模型信号传递

## 场景标签

 · 领域:机器学习研究/模型合并

## 证据(README 行号)

> L5: Make the experts inside two different MoE models talk to each other, without retraining either model.
> L19: What I wanted to know was whether the experts themselves could share information. Take two off-the-shelf MoEs that 
> L105: The tests, the leak audits and a mock version of the chat all run on CPU. The real 30B runs need two 65 GB GPUs, o

## 星数曲线

```mermaid
xychart-beta
    title "dev-boz/BLaMMoE 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 17
    line [10, 11, 13, 14, 15, 16, 16]
```

2026-12-14 10 → 2026-12-25 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `6bb62f2a1a33` · [字段定义](../../DATASET.md)*
