# ShaddockNH3/MediMeowtAgent

⭐ 31 · Python · MIT · 推送 2026-04-20 · [GitHub](https://github.com/ShaddockNH3/MediMeowtAgent) · 个人维护 · 中文 README

**面向医院的 LLM 智能体预诊与病历生成系统（课程项目）**

福州大学软件工程课程项目，构建医院预诊系统：患者经文本/图片多模态输入描述病情，系统用 LangChain+Chroma 做 RAG 医学知识检索，调用智谱 GLM 生成结构化病历草稿，再由医生审核。前后端分离为 Vue 3 前端、FastAPI 后端与 AI 服务三个组件，使用 MariaDB/MySQL 与 gRPC。README 给出三服务分别以 venv 与 npm 启动的步骤及测试账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段流程：多模态输入→RAG 检索增强→结构化病历生成
- LangChain + Chroma 向量库做医学知识检索
- AI 生成草稿后由医生审核的闭环设计
- Vue 3 + FastAPI + MariaDB 三服务架构，含 gRPC 内部通信

## 适用场景

- 医院预诊环节让 AI 先采集病情、医生审核病历
- 患者候诊时以自然语言和图片描述症状
- 作为 LLM 智能体 + RAG 的课程/教学参考实现

## 场景标签

`RAG` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L27: 我们的解决方案是一个**三阶段AI分析流程**，实现多模态输入、RAG检索和结构化病历生成：
> L47: 1. **LLM推理**: 基于zhipuGLM模型，结合检索结果生成结构化病历内容。
> L79: - **zhipuGLM**: 智谱GLM大语言模型

## 星数曲线

```mermaid
xychart-beta
    title "ShaddockNH3/MediMeowtAgent 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-24"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-17 31 → 2026-12-24 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ae37ba3fed17` · [字段定义](../../DATASET.md)*
