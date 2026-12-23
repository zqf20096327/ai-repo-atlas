# datajuicer/data-juicer

⭐ 7,350 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/datajuicer/data-juicer) · [官网](https://datajuicer.github.io/data-juicer/) · 组织维护 · 中文 README

**面向基础模型时代的数据处理系统，覆盖清洗/合成/分析**

Data-Juicer 将数据处理组织为可组合的基础设施：提供 200+ 覆盖文本、图像、音频、视频与多模态数据的算子，以 YAML recipe 定义可复现的处理管线，支持热重载、算子融合、自适应并行与基于 Ray 的分布式扩展，官方给出 50 节点处理 70B 样本的性能数据。面向基础模型预训练/微调数据整理、agent 交互轨迹清洗、RAG 索引构建等场景。通过 PyPI 安装，也提供 JupyterLab Playground 与 DJ Copilot 零安装探索方式。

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
- YAML recipe 管线可版本化、分享与复现
- 支持 Ray 集群分布式与 CUDA 加速、自动算子融合
- 内置 tracing 用于调试、审计与迭代改进

## 适用场景

- 为预训练/微调整理网络规模语料并去重
- 清洗与结构化 agent 工具调用轨迹数据
- 为 RAG 构建抽取、分块与去重处理管线
- 对基准测试做污染过滤（benchmark contamination filter）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L19: Data-Juicer (DJ) transforms raw data chaos into AI-ready intelligence. It treats data processing as *composable inf
> L46: - **200+ operators** spanning text, image, audio, video, and multimodal data
> L52: - **Foundation Models**: Pre-training, fine-tuning, RL, and evaluation-grade curation

## 星数曲线

```mermaid
xychart-beta
    title "datajuicer/data-juicer 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7260 --> 7358
    line [7268, 7270, 7274, 7278, 7284, 7286, 7288, 7293, 7299, 7303, 7304, 7306, 7313, 7315, 7317, 7316, 7321, 7329, 7330, 7337, 7338, 7339, 7344, 7350, 7350]
```

2026-11-24 7,268 → 2026-12-23 7,350（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `478370816881` · [字段定义](../../DATASET.md)*
