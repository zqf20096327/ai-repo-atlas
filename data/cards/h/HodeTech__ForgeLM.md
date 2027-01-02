# HodeTech/ForgeLM

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/HodeTech/ForgeLM) · [官网](https://hodetech.github.io/ForgeLM/) · 组织维护 · 中文 README

**配置驱动的 LLM 微调工具，附审计证据与合规导出**

ForgeLM 将经校验的 YAML 配置转换为微调运行、保存的模型和审计记录。支持 SFT、DPO、SimPO、KTO、ORPO、GRPO 六种对齐方法及顺序流水线，提供数据集审计（PII、重复、泄漏）、可选的安全评估门禁、人工审批阶段与哈希链审计日志，并可生成 EU AI Act 合规导出。微调基于 Hugging Face 模型，服务交给 Ollama/vLLM/TGI/llama.cpp 等工具；核心包可在无 GPU 环境下安装运行，QLoRA 训练需 Linux+CUDA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种对齐方法（SFT/DPO/SimPO/KTO/ORPO/GRPO）与多阶段流水线
- 哈希链审计日志、模型完整性清单与可选合规导出
- 数据集审计：PII、密钥、重复、泄漏检测
- CLI 稳定退出码便于 CI/CD 流水线集成

## 适用场景

- 以可复现方式对 Hugging Face 模型做微调实验
- 为训练流程留存可审查的审计证据
- 需要 EU AI Act 文档化输出的合规场景
- 训练前审查语料的隐私与质量问题

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L19: ForgeLM turns a validated YAML configuration into a fine-tuning run, a saved model,
> L33: |Move beyond a single SFT run|**SFT · DPO · SimPO · KTO · ORPO · GRPO** (SimPO and ORPO use experimental TRL APIs),
> L39: ForgeLM fine-tunes existing Hugging Face models. Serving is handed off to tools such

## 星数曲线

```mermaid
xychart-beta
    title "HodeTech/ForgeLM 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `194a8e5e204b` · [字段定义](../../DATASET.md)*
