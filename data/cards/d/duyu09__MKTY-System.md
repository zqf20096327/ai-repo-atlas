# duyu09/MKTY-System

⭐ 19 · Vue · MIT · 推送 2026-12-19 · [GitHub](https://github.com/duyu09/MKTY-System) · [官网](https://doi.org/10.5281/zenodo.17444889) · 个人维护 · 中文 README

**面向医患的 LLM 多模态健康管理及诊断辅助系统**

本科毕业设计项目：基于 LLM 与多模态 AI 的健康管理与诊断辅助分布式系统，含注册登录、多模态智能诊断辅助、医疗问答、病历管理、诊断清单等九个模块。后端 Python Flask + MySQL + RabbitMQ 微服务，前端 Vue3/Element Plus。AI 侧级联 BioMedCLIP 与 MarianMT 分析医学图像输出中文诊断概率，医疗问答由 LoRA 微调 Qwen2.5-3B-Instruct 得到的 MKTY-3B-Chat 驱动，另有自研多智能体 LLMDM 讨论机制与融合医学文本的 GRU 时序预测模型。模型权重与训练数据在 Hugging Face 开源。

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

- BioMedCLIP + MarianMT 级联的多模态医学图像诊断辅助
- MKTY-3B-Chat：LoRA 微调的 3.09B 中文医疗问答模型，权重公开
- 自研 LLMDM 多智能体讨论机制，BigBird 向量距离评估收敛
- FFT 频域与医学文本交叉注意力的 GRU 时序预测模型

## 适用场景

- 上传医学影像获取多种中文诊断描述的相对概率
- 与医疗大模型进行问答与深度病情讨论
- 管理个人病历与诊断清单
- 基于临床文本描述做医疗时序预测

## 场景标签

`多智能体` `多模态` `微调` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L25: &nbsp;&nbsp;&nbsp;&nbsp;To explore the potential of Internet and AI technologies, especially LLMs and multimodal AI
> L29: &nbsp;&nbsp;&nbsp;&nbsp;On the AI service side, the “Multimodal Intelligent Diagnosis Assistance” module is based o
> L62: &nbsp;&nbsp;&nbsp;&nbsp;With a parameter size of `3.09B` and quantization precision of `BF16`, the model has been f

## 星数曲线

```mermaid
xychart-beta
    title "duyu09/MKTY-System 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-12-21", "2026-12-26", "2026-12-28"]
    y-axis "stars" 18 --> 22
    line [21, 20, 19, 19]
```

2026-10-18 21 → 2026-12-28 19（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `71d85f9cfb00` · [字段定义](../../DATASET.md)*
