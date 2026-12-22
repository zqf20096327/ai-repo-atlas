# Rayyan9477/Solace-AI

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Rayyan9477/Solace-AI) · 个人维护

**面向心理健康支持的多智能体后端平台，提供基于循证疗法的个性化对话**

由 10 个 FastAPI 微服务组成的分布式后端平台，通过 LangGraph 编排多智能体工作流，提供 CBT/DBT/ACT 等循证干预、OCEAN 人格实时评分、5 层认知记忆体系（Redis/PostgreSQL/Weaviate）与映射 C-SSRS 的 4 层危机防护。数据面由 Kafka 事件流连接，配备 AES-256-GCM 加密、行级安全与服务间签名令牌认证。README 明确声明其非 FDA 认证医疗器械，不能替代专业临床诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 编排的多智能体临床工作流与 Devil's Advocate 反偏倚智能体
- 覆盖 PHQ-9/GAD-7 筛查结果的 Stepped Care 分级干预（Level 0–4）
- 5 层认知记忆体系，危机披露内容永不衰减的安全覆盖
- 基于 C-SSRS 的持续危机筛查，高危披露绕过生成延迟直接给出本地危机资源

## 适用场景

- 为心理健康支持应用搭建符合临床安全护栏的对话后端
- 以分级照护流程提供 CBT/DBT 等循证干预
- 对用户披露进行持续自杀风险筛查并触发危机响应

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L12: Solace-AI is an enterprise-grade backend platform designed to provide evidence-based, clinically grounded, and pers
> L20: - **Evidence-Based Interventions**: Dynamic therapeutic planning and delivery covering Cognitive Behavioral Therapy
> L144: Solace-AI is designed as an AI-powered conversational support companion and mental health screening aid. **It is n

## 星数曲线

```mermaid
xychart-beta
    title "Rayyan9477/Solace-AI 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-23 21 → 2026-12-22 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `d9af91753b61` · [字段定义](../../DATASET.md)*
