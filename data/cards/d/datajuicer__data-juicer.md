# datajuicer/data-juicer

⭐ 7,304 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/datajuicer/data-juicer) · [官网](https://datajuicer.github.io/data-juicer/) · 组织维护 · 中文 README

**面向基础模型研发的数据处理系统：清洗/合成/分析数据**

定位为「基础模型时代的数据操作系统」，提供 200+ 算子覆盖文本、图像、音频、视频与多模态数据的清洗、去重、合成与分析，支持 YAML 配方式可复现流水线、热重载算子、Ray 分布式执行与自动算子融合优化，从单机扩展到千节点集群。附自然语言数据精炼模型 Juicer、JupyterLab Playground 教程与 DJ Copilot。由阿里云 PAI 团队维护，其云产品已集成；支持 PyPI 安装与 Docker 镜像。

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

- 200+ 算子覆盖文本/图像/音频/视频/多模态数据
- Recipe-first YAML 流水线可版本化、分享与复现
- Ray 分布式执行：50 节点 2 小时处理 70B 样本
- 自然语言数据精炼模型 Juicer 提供 HuggingFace/ModelScope 试用

## 适用场景

- 为预训练/微调/RL 去重和清洗网络级语料
- 整理 agent 交互轨迹并做去标识化与质量把关
- 为领域 RAG 构建索引前的抽取、分块与去重
- 检测训练数据与基准测试的 n-gram 重叠污染

## 场景标签

 · 领域:AI 数据基础设施/数据处理

## 证据(README 行号)

> L19: Data-Juicer (DJ) transforms raw data chaos into AI-ready intelligence. It treats data processing as *composable inf
> L56: - **Foundation Models**: Pre-training, fine-tuning, RL, and evaluation-grade curation
> L63: - **Optimization**: Automatic OP fusion (2-10x speedup), adaptive parallelism, CUDA acceleration, robustness

## 星数曲线

```mermaid
xychart-beta
    title "datajuicer/data-juicer 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7170 --> 7316
    line [7182, 7229, 7234, 7241, 7244, 7245, 7247, 7248, 7250, 7252, 7258, 7260, 7265, 7266, 7268, 7270, 7274, 7278, 7284, 7286, 7288, 7293, 7299, 7303, 7304, 7304]
```

2026-11-07 7,182 → 2026-12-07 7,304（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `3b4ae4879c02` · [字段定义](../../DATASET.md)*
