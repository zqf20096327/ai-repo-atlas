# InternScience/GraphGen

⭐ 1,247 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/InternScience/GraphGen) · [官网](https://chenzihong.gitbook.io/graphgen-cookbook/) · 组织维护 · 中文 README

**基于知识图谱的合成数据生成框架：为 LLM 训练生成 QA 数据**

GraphGen 是一个由知识图谱引导的合成数据生成框架：从源文本构建细粒度知识图谱，用期望校准误差识别 LLM 的知识缺口，优先生成针对高价值长尾知识的 QA 对；结合多跳邻域采样与风格控制生成以多样化输出，支持 atomic/aggregated/CoT/multi-hop/VQA 及选择题、填空、判断等题型。安装方式包括 uv 环境、PyPI、源码与 Docker，生成后可配合 LLaMA-Factory 和 xtuner 微调模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识图谱引导，基于期望校准误差识别知识缺口并定向生成 QA 对
- 支持多种数据类型：atomic/aggregated/CoT/multi-hop/VQA/多选/填空/判断
- 多种推理后端与客户端：HF Transformers、SGLang、vllm、Ollama、HTTP
- 提供 Gradio Demo（Hugging Face/ModelScope）与 Docker 部署

## 适用场景

- 为 SFT/预训练/RLVR 批量生成训练用 QA 数据
- 从 PDF、CSV、数据库等来源构建领域知识问答数据集
- 生成教育场景的客观题（选择题/填空/判断）语料

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L32: GraphGen is a framework for synthetic data generation guided by knowledge graphs. Please check the **paper** and be
> L37: After data generation, you can use LLaMA-Factory and xtuner to finetune your LLMs.
> L98: We support various LLM inference servers, API servers, inference clients, input file formats, data modalities, outp

## 星数曲线

```mermaid
xychart-beta
    title "InternScience/GraphGen 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1235 --> 1248
    line [1237, 1236, 1237, 1236, 1237, 1238, 1241, 1242, 1243, 1246, 1247, 1247]
```

2026-12-03 1,237 → 2027-01-01 1,247（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0ba1c114de4f` · [字段定义](../../DATASET.md)*
