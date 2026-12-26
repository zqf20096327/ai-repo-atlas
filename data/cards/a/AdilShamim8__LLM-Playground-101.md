# AdilShamim8/LLM-Playground-101

⭐ 10 · Python · MIT · 推送 2026-10-14 · [GitHub](https://github.com/AdilShamim8/LLM-Playground-101) · [官网](https://llmplayground.space-z.ai) · 个人维护

**从零实现的 LLM 全流程训练与部署框架，供工程师学习与搭建**

从原始网页数据到生产 API 部署的完整 LLM 管线实现：网页爬取与 Common Crawl 处理、RefinedWeb/Dolma/FineWeb 三套清洗流程、自研 Byte-Level BPE 分词器、GPT/DeepSeek(MLA+MoE)/Gemma/Qwen 多种架构、多种解码策略生成，以及预训练、SFT（含自研 LoRA）、奖励建模、PPO/RLHF 与可验证奖励训练。附带 OpenAI 兼容 API、Web UI、Docker/K8s 部署、Prometheus 监控与 PostgreSQL 持久化。面向希望自行理解并构建各层组件的工程师，README 同时提供教程文档与可视化链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现 BPE 分词器与 GPT/DeepSeek/Gemma/Qwen 多架构（含 MLA、MoE）
- 覆盖预训练、SFT、奖励建模、PPO/RLHF 与可验证奖励的完整训练管线
- 提供 OpenAI 兼容 API、JWT 鉴权、Prometheus 指标与 Docker/K8s 部署配置
- README 含教程文档、可视化链接与端到端运行脚本

## 适用场景

- 从零学习 LLM 预训练到 RLHF 的完整流程
- 在自有数据上训练和微调小型语言模型
- 搭建带 API 与监控的生产级推理服务
- 研究 MLA、MoE、LoRA 等架构与训练技术实现

## 场景标签

`教程课程` `微调` `模型训练` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L23: **LLM Playground** is a production-grade framework implementing the complete
> L39: Most LLM repositories either wrap an existing framework (HuggingFace,
> L377: ## Training Pipeline

## 星数曲线

```mermaid
xychart-beta
    title "AdilShamim8/LLM-Playground-101 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-24 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `24c3f7aa6523` · [字段定义](../../DATASET.md)*
