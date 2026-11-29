# XMUDeepLIT/LegalGraphRAG

⭐ 74 · Python · 推送 2026-10-31 · [GitHub](https://github.com/XMUDeepLIT/LegalGraphRAG) · [官网](https://arxiv.org/abs/2605.28120) · 组织维护 · 中文 README

**法律判决预测的多智能体图检索 RAG 评测框架（ACL'26 论文官方代码）**

ACL'26 论文的官方代码，提供法律判决预测的主实验可复现管线：基于 14,049 案例的图谱语料构建图数据库，结合多智能体图检索与 LLM 生成罪名、法条与刑期预测，并配套 CAIL（568 案）与 CMDL（1,374 条）评测集及准确率/Micro-F1/绝对误差计算脚本。内置多个基线协议（direct、naive_rag、raptor 等），支持 Qwen3-8B 等本地模型与 GPT-4o-mini 等 API 模型，嵌入服务默认走本地 Ollama 端点（bge-m3）。运行需 CUDA 环境与按 worker 加载 8B 模型的显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14,049 案例图谱语料与 568 案 CAIL 评测集随仓库附带（含 SHA256 校验）
- 罪名/法条/刑期三类指标的自动评测脚本
- 内置 direct 与多种检索基线协议（naive_rag、raptor、gretriever 等）
- 多 GPU 执行，案例自动分配到指定设备

## 适用场景

- 复现论文法律判决预测的主实验结果
- 在 CAIL/CMDL 数据集上对比不同 RAG 检索协议
- 构建中文法律领域的图检索增强管线

## 场景标签

`多智能体` `模型评测` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: > An evaluation framework for legal judgment prediction that integrates multi-agent graph retrieval and provides a r
> L8: - ✅ **Multi-Model Support**: Supports Qwen, DeepSeek, GPT, InternLM, GLM, Gemma, and more.

## 星数曲线

```mermaid
xychart-beta
    title "XMUDeepLIT/LegalGraphRAG 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-20", "2026-11-29"]
    y-axis "stars" 63 --> 75
    line [64, 65, 66, 67, 64, 70, 71, 73, 74, 74]
```

2026-10-27 64 → 2026-11-29 74（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `60f3824c43e6` · [字段定义](../../DATASET.md)*
