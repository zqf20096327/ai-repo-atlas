# Snailclimb/interview-guide

⭐ 3,629 · Java · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Snailclimb/interview-guide) · [官网](https://javaguide.cn/zhuanlan/interview-guide.html) · 个人维护 · 中文 README

**为求职者与 HR 提供简历分析、模拟面试与 RAG 知识库的 AI 平台**

InterviewGuide 是基于 Spring Boot 4.1、Java 25、Spring AI 2.0、React、PostgreSQL/pgvector、Redis 与 RustFS 构建的开源 AI 面试平台。功能覆盖多格式简历解析与异步 AI 分析、10+ 方向的 Skill 驱动模拟面试（文字与实时语音，WebSocket + 千问3 ASR/TTS）、知识库文档向量化与 RAG 问答、从知识库生成题库并执行专项面试，以及多 Provider 模型配置。项目声明完整功能免费开源，配套教程为付费内容；Docker 可一键部署前后端与依赖服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 简历多格式解析 + Redis Stream 异步分析 + PDF 报告导出
- Skill 驱动出题（10+ 面试方向）与统一文字/语音评估引擎
- pgvector RAG 检索增强与 SSE 流式问答
- 多 Provider 管理：DashScope、LM Studio、Kimi、DeepSeek、GLM 等兼容接入

## 适用场景

- 上传简历获得 AI 分析报告并导出 PDF
- 用文字或实时语音做模拟面试并获取评估报告
- 搭建知识库做 RAG 问答并从文档生成题库面试
- 求职者、HR、培训机构管理面试安排与日程

## 场景标签

`语音 Agent` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L11: InterviewGuide 是一个集成了简历分析、模拟面试（文字 + 语音）、面试安排、知识库管理、知识库题库面试和多模型配置的智能面试辅助平台。系统利用大语言模型（LLM）、向量数据库、Redis Stream 异步任务和实时
> L81: - **Skill 驱动出题**：内置 10+ 面试方向（Java 后端、阿里/字节/腾讯专项、前端、Python、算法、系统设计、测开、AI Agent 等），每个方向由 `SKILL.md` 定义考察范围、难度分布和参考知识库
> L127: - **多 Provider 管理**：内置 DashScope、LM Studio、Kimi、DeepSeek、GLM 等 OpenAI 兼容 Provider 配置。

## 星数曲线

```mermaid
xychart-beta
    title "Snailclimb/interview-guide 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3531 --> 3633
    line [3539, 3545, 3548, 3551, 3552, 3558, 3566, 3569, 3575, 3578, 3580, 3586, 3590, 3593, 3596, 3598, 3603, 3606, 3608, 3610, 3613, 3615, 3616, 3618, 3620, 3625]
```

2026-11-25 3,539 → 2026-12-24 3,625（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `c1afcec6c583` · [字段定义](../../DATASET.md)*
