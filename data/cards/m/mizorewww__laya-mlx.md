# mizorewww/laya-mlx

⭐ 7,139 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/mizorewww/laya-mlx) · [官网](https://pypi.org/project/laya-mlx/) · 个人维护 · 中文 README

**在 Apple Silicon 上本地运行 Laya 类型化决策模型的 MLX 运行时**

以 MLX 原生运行 Laya 权重的推理包：通过一次双向前向传播，对受限问题（选项选择、量规打分、真假判断）输出带校准概率的答案，不生成 token、无需解析 JSON，也不依赖 PyTorch、Transformers 或云端 API。提供 choice/score/noul 三类问题接口、语言路由、批量与长文档处理、置信度门槛、大选项集筛选，以及 CLI/HTTP/MCP 服务与多框架集成 extras。要求 Apple Silicon、macOS 14+、Python 3.11+；为上游仓库的独立移植，训练与微调不在范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次前向传播输出校准概率，不生成 token
- M3 Max FP16 下短问题中位延迟 13.4 ms（多语检查点 7.4 ms）
- choice/score/noul 三类受限问题接口
- CLI、HTTP、MCP 服务与 LangChain/LlamaIndex 等 extras 集成

## 适用场景

- 在本地对候选选项做概率化决策（如路由、判分）
- 对接自动化流程做低延迟真假判断与量规评分
- 游戏或机器人中高频局部决策（如 Snake 演示）
- 低置信度结果标记后转人工复核

## 场景标签

 · 领域:机器学习/本地推理

## 证据(README 行号)

> L7: Laya answers constrained questions (pick an option, score against a rubric, judge true or
> L8: false) with calibrated probabilities from one bidirectional forward pass. It generates no
> L10: Laya weights in MLX,

## 星数曲线

```mermaid
xychart-beta
    title "mizorewww/laya-mlx 星数(近 25 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 7007 --> 7151
    line [7037, 7045, 7050, 7055, 7019, 7076, 7088, 7092, 7093, 7102, 7101, 7103, 7108, 7110, 7111, 7113, 7115, 7117, 7120, 7126, 7130, 7133, 7136, 7138, 7139]
```

2026-10-30 7,037 → 2026-12-02 7,139（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `2b45b44afdd2` · [字段定义](../../DATASET.md)*
