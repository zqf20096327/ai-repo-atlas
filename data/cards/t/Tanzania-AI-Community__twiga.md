# Tanzania-AI-Community/twiga

⭐ 55 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Tanzania-AI-Community/twiga) · [官网](https://ai.or.tz/) · 组织维护

**面向坦桑尼亚教师的 WhatsApp 生成式 AI 聊天机器人**

由 Tanzania AI Community 与开源贡献者构建的 WhatsApp 聊天机器人，使用 RAG 将 LLM 能力与坦桑尼亚教育研究院（TIE）的课程与教科书知识结合，供教师生成试题、编写教案、检索教材信息。项目获 2024 Meta Llama Impact Grant 创新奖，由 Meta、Neon、Modal 赞助；FastAPI 服务暴露 /metrics 端点，附带 Prometheus + Grafana 监控栈（docker compose 启动）。文档位于 docs/ 目录，社区通过 Discord 与 GitHub Discussions 协作。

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

- 基于 RAG 结合 TIE 课程与教材知识回答教师提问
- 支持生成试题、编写教案、检索教材信息等教育应用
- FastAPI 暴露 /metrics，附带 Prometheus + Grafana 监控栈
- 获 2024 Meta Llama Impact Grant Innovation Award

## 适用场景

- 让教师通过 WhatsApp 生成考试题与教案
- 在聊天中检索坦桑尼亚教材与课程信息

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L11: Twiga is a WhatsApp chatbot designed specifically for Tanzanian teachers, and is being built by the Tanzania AI Com
> L192: - The FastAPI service now exposes `GET /metrics`, backed by `prometheus-fastapi-instrumentator` and custom counter

## 星数曲线

```mermaid
xychart-beta
    title "Tanzania-AI-Community/twiga 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-11-13 54 → 2026-12-12 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `e258391eea00` · [字段定义](../../DATASET.md)*
