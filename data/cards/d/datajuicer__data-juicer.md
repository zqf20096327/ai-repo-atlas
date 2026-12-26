# datajuicer/data-juicer

⭐ 7,361 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/datajuicer/data-juicer) · [官网](https://datajuicer.github.io/data-juicer/) · 组织维护

**面向基础模型的全生命周期数据处理系统**

将数据处理封装为可组合基础设施的开源库：提供 200+ 算子覆盖文本、图像、音频、视频与多模态数据的清洗、合成、去重与分析，支持预训练语料整理、agent 交互轨迹清洗和 RAG 索引构建。管线以可版本化的 YAML recipe 表达，支持算子热重载与 Ray 分布式运行（README 给出 50 节点 6400 核处理 70B 样本的规模数据），并内置追踪观测、OP 融合优化与 CUDA 加速。安装方式为 pip，同时提供 JupyterLab 教程环境、dj-skill 技能包与 dj-mcp 远程接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 200+ 覆盖文本/图像/音频/视频/多模态的算子
- Recipe-first：YAML 管线可版本化、共享与 fork
- Ray 分布式与 GPU actor 规划、自适应微批处理
- dj-skill 将技能包安装进本地 agent，dj-mcp 提供远程访问

## 适用场景

- 为预训练/微调去重和清洗网页级语料
- 清洗与结构化 agent 工具调用轨迹并做 PII 脱敏
- 为 RAG 构建语义分块与去重索引
- 在 Ray 集群上大规模处理多模态数据集

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L19: Data-Juicer (DJ) transforms raw data chaos into AI-ready intelligence. It treats data processing as *composable inf
> L75: - **200+ operators** spanning text, image, audio, video, and multimodal data
> L81: - **Foundation Models**: Pre-training, fine-tuning, RL, and evaluation-grade curation

## 星数曲线

```mermaid
xychart-beta
    title "datajuicer/data-juicer 星数(近 24 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7270 --> 7369
    line [7278, 7284, 7286, 7288, 7293, 7299, 7303, 7304, 7306, 7313, 7315, 7317, 7316, 7321, 7329, 7330, 7337, 7338, 7339, 7344, 7350, 7354, 7356, 7361]
```

2026-11-27 7,278 → 2026-12-26 7,361（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b3ea9f39bba2` · [字段定义](../../DATASET.md)*
