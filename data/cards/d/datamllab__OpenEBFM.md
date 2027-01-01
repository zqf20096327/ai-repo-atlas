# datamllab/OpenEBFM

⭐ 817 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/datamllab/OpenEBFM) · 组织维护 · 中文 README

**训练与扩展能量基础模型的开源研究代码库**

提供能量基础模型（Energy-based Foundation Model）的完整训练代码：覆盖 climbmix、dclm、fineweb、owt 等语料的下载与分词、预训练与 SFT 两类训练任务、BPB 与 QA 评估、以及基于发布模型的浏览器聊天演示。面向研究者复现能量模型预训练与 scaling law 实验；通过 uv 管理依赖，检查点导出为 Transformers 格式并发布于 Hugging Face 集合，训练长度由 TARGET_TOTAL_TOKENS 控制，技术报告见 arXiv。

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

- 预训练与 SFT 全流程脚本，配置由 configs/train.yaml 与命令行参数控制
- 发布 135M/477M/974M 预训练检查点及 FineWeb SFT 聊天模型于 Hugging Face
- 内置 scaling law 实验：验证 BPB 与 zero-shot 准确率随模型规模与 token 数的变化
- 按 valid_bpb 自动导出最优 HF 权重，含 export_provenance.json 溯源记录

## 适用场景

- 复现能量基础模型的预训练与 scaling law 实验
- 基于发布的检查点做 SFT 微调与 QA 评估
- 本地起浏览器聊天服务与 SFT 模型对话

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7:  Open-source code for training and scaling Energy-based Foundation Models
> L44: TARGET_TOTAL_TOKENS=100000000 bash runs/train.sh
> L66: The collection includes 135M, 477M, and 974M models trained on DCLM, FineWeb, and

## 星数曲线

```mermaid
xychart-beta
    title "datamllab/OpenEBFM 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 475 --> 848
    line [506, 520, 531, 540, 547, 560, 583, 591, 598, 602, 615, 631, 640, 650, 659, 669, 678, 692, 703, 712, 719, 732, 758, 777, 800, 810, 817]
```

2026-12-03 506 → 2027-01-01 817（+311）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `799d3f2ef0b3` · [字段定义](../../DATASET.md)*
