# CastelDazur/awesome-local-ai

⭐ 28 · CC0-1.0 · 推送 2026-12-24 · [GitHub](https://github.com/CastelDazur/awesome-local-ai) · 个人维护

**本地运行 AI 的工具与框架策展清单：推理、RAG、编排、监控**

一份按本地运行 AI 模型这一条件收录的工具清单，目标读者是在自有 GPU/硬件上跑模型而不调用云 API 的用户。条目按推理引擎、Python 绑定、量化优化、微调、RAG 与知识、编排与 Agent、模型管理、监控、UI、代码助手、语音等类别组织，每条附一句事实性说明，并标注条目是否另有云端或付费选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 10+ 类别组织的本地 AI 工具清单（推理引擎/量化/微调/RAG/编排/监控/UI/代码助手/语音）
- 覆盖 NVIDIA、AMD、Intel、Apple Silicon 等硬件后端的推理工具条目
- 对有云端或付费选项的条目在条目内予以标注
- 条目间关联说明，如 Ollama 封装 llama.cpp、合并量化脚本服务两者

## 适用场景

- 挑选在自己 GPU 上本地运行 LLM 的推理引擎
- 搭建不外发数据的本地 RAG 与知识库工具链
- 查找本地微调（LoRA/QLoRA）与量化工具
- 为本地模型选择监控、评测与聊天界面

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > A curated list of tools, frameworks, and resources for running AI models on your own hardware. No cloud required.
> L5: If you run models on your own GPU instead of calling an API, this list is for you. The tools run on your own hardwar
> L9: ## Inference Engines

## 星数曲线

```mermaid
xychart-beta
    title "CastelDazur/awesome-local-ai 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-05", "2026-12-07", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 27, 28, 28]
```

2026-11-27 26 → 2026-12-26 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `10b0c98762c9` · [字段定义](../../DATASET.md)*
