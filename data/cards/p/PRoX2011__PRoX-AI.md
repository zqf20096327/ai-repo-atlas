# PRoX2011/PRoX-AI

⭐ 196 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/PRoX2011/PRoX-AI) · 个人维护

**在单张消费级 GPU 上从零训练小型 LLM 的训练与推理代码库**

基于 PyTorch 的极简训练与推理代码库，用于在单张 8 GB+ VRAM 消费级 GPU 上从零训练小型 LLM。提供 4 个模型：151M 的 Fluorite 与 304M 的 Quartz，均有带 Wikipedia 检索的变体。训练需 8 GB+ CUDA GPU（约 21-38 GB 磁盘），推理可在 GPU 或 CPU 运行。权重不入库，需下载 checkpoint 或自行训练；支持交互式聊天、单轮 prompt、raw completion、采样温度等参数，数据集经 datasets.json 配置，支持 parquet/jsonl/txt 格式。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个从零训练模型，两种规模（151M/304M），部分带 Wikipedia 检索
- 单张 8 GB+ CUDA GPU 完成训练，推理支持 GPU 或 CPU
- datasets.json 配置自定义数据集，支持 parquet/jsonl/txt 格式
- 交互聊天命令 /wiki、/reset、/exit，及 --prompt 单轮模式

## 适用场景

- 我只有一张消费级 GPU，想完整走一遍从数据下载到预训练、SFT 的流程
- 我训练了自己的 checkpoint，想在本地 CPU/GPU 上跑交互对话
- 我想接入自己的 parquet/jsonl 数据集训练小模型

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Minimal PyTorch training and inference codebase for small LLMs trained from scratch on a single consumer GPU (8 GB+ 
> L9: |Fluorite|151M|1,024|Base chat model (very dumb)|docs/FLUORITE.md|
> L16: Requires Python 3.10+. Training needs an 8 GB+ CUDA GPU; inference runs on GPU or CPU.

## 星数曲线

```mermaid
xychart-beta
    title "PRoX2011/PRoX-AI 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 157 --> 199
    line [160, 185, 196, 196]
```

2026-12-30 160 → 2027-01-02 196（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f8394e043ec8` · [字段定义](../../DATASET.md)*
