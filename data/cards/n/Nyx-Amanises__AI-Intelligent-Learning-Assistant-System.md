# Nyx-Amanises/AI-Intelligent-Learning-Assistant-System

⭐ 13 · Java · 推送 2026-12-31 · [GitHub](https://github.com/Nyx-Amanises/AI-Intelligent-Learning-Assistant-System) · [官网](https://ai-intelligent-learning-assistant-s.vercel.app) · 个人维护 · 中文 README

**面向学习者的全栈 AI 学习助手：RAG 检索、出题练习与学习分析**

基于 Spring Boot 3.3 + Vue 3 的全栈 Web 应用，围绕学习资料构建闭环：上传 PDF/DOCX 等资料后解析分块并向量化入库，提供 BM25+RRF 混合等四种检索策略，据此生成总结与题集、支持在线作答与错题复盘，并内置检索指标（Hit@K/MRR）与类 RAGAs 生成端抽检的评测台；Agent 助手支持 SSE 流式输出、多轮记忆与 20 个受控工具调用。普通用户零配置使用，模型 API Key 由管理员集中维护；提供 Docker Compose 与本地手动两种启动方式。README 声明项目定位为学习、毕业设计与作品集展示用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种 RAG 检索策略与跨资料联合检索，命中结果标注页码与章节出处
- 异步评测台支持 Hit@K / Recall@K / MRR 与忠实度、相关性、拒答率抽检
- Agent 助手带多轮记忆、结构化交互卡片与 20 个受控业务工具
- 无文字层扫描 PDF 自动调用视觉大模型 OCR 兜底提取

## 适用场景

- 上传课程资料后自动生成复习提纲与练习题并刷题复盘
- 为 RAG 检索策略做指标评测与多轮实验对比
- 通过对话式 Agent 助手溯源问答学习资料
- 作为毕业设计或 RAG 工程化的参考项目阅读部署

## 场景标签

`RAG` `模型评测` `文档问答` · 领域:评测与运维

## 证据(README 行号)

> L5: > 一个面向自由学习与课程复习的全栈 AI 学习系统，围绕「**学习资料库阅读 → 个人资料解析与向量化 → BM25+RRF 混合 RAG 检索 → AI 总结/出题 → 在线练习与错题复盘 → 语雀风个人笔记 → Agent 工
> L13: - **工程化 RAG 与双维度评测体系**：基于 Qdrant + Okapi BM25，支持 **文本检索、纯向量检索、向量+词面重排、BM25+RRF 混合检索** 四种策略与**跨资料联合检索**；内置异步化 RAG 评测
> L15: - **Agent 学习助手与语雀风三栏笔记**：支持 SSE 流式输出、多轮上下文记忆、结构化反问卡片（单选/多选）、动态交互卡片（随堂小测/步骤条/资源导入/快捷导航）以及 20 个受控业务工具；内置三栏全屏富文本笔记工作台（

## 星数曲线

```mermaid
xychart-beta
    title "Nyx-Amanises/AI-Intelligent-Learning-Assistant-System 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `46b7bb6c35a1` · [字段定义](../../DATASET.md)*
