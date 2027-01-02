# theBlackfish01/FiberWatchCLI

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-08-09 · [GitHub](https://github.com/theBlackfish01/FiberWatchCLI) · 个人维护 · 中文 README

**面向光纤传感研究者的 OTDR/Φ-OTDR 故障检测与定位 CLI 工具包**

命令行工具包，对两类光纤传感数据训练、评估与解释 ML 模型：OTDR 一维轨迹做异常检测、故障类型判别与位置定位（GRU-AE/TCN/TST），Φ-OTDR/DAS 时间-通道矩阵做事件分类（CNN/TCN/TFT）。评估输出可视化诊断图，并可选调用视觉 LLM 生成自然语言解释，OTDR 侧支持经 Pinecone 索引的 RAG 引用策划资料。神经训练与冻结推理强制要求 CUDA，不回退 CPU；README 的泛化实验结果声明限于单一公开数据集的回溯性评估。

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

- 两条数据轨道：OTDR 故障类型/位置定位，Φ-OTDR 六类事件分类
- 可选 LLM 解释步骤，支持带 RAG 引用策划资料（Pinecone + OpenAI 嵌入）
- 内置采集时代迁移与开集评估协议、会话级划分清单与哈希校验
- OTDR 实验性 zero-shot 故障分类路径（仅限 CUDA）

## 适用场景

- 对 OTDR 轨迹数据训练异常检测与故障定位模型
- 对 Φ-OTDR/DAS 矩阵数据做事件分类并生成解释报告
- 研究跨采集时代的模型迁移与少样本注册协议

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: FiberWatch is a CLI toolkit to **train**, **evaluate**, and **explain** ML models for two sensing modes:
> L5: * **OTDR** (classic reflectometry) — 1-D fiber traces, anomaly detection + fault type/position.
> L6: * **Φ-OTDR / DAS** (distributed acoustic sensing) — time-channel mats, human activity / event classification.
> L34:  1. **Detection** (GRU-AE reconstruction error)

## 星数曲线

```mermaid
xychart-beta
    title "theBlackfish01/FiberWatchCLI 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3cb3e25a2589` · [字段定义](../../DATASET.md)*
