# Robyn-Collie/QuizWeaver

⭐ 10 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Robyn-Collie/QuizWeaver) · 个人维护

**面向教师的隐私优先 LLM 辅助教学平台：生成测验与教案**

面向教育工作者的开源教学平台，从教师本人的课程内容生成课程标准对齐的测验、学习材料、评分量规与分层变体。机制上采用双轨架构：语言模型（Gemini/Claude/OpenAI/Ollama 本地模型）只产出草稿，标准对齐、Bloom's/DOK 认知框架、阅读等级等由确定性规则系统处理，教师审核后才能交付学生。本地 SQLite 存储，发送前经规则式隐私守卫替换学生姓名为占位符；LLM 调用统一经 LiteLLM 网关，支持按教师预算与数据策略路由，Mock 模式可零成本体验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Generator+Critic 多代理测验生成管线，支持 10 种题型
- 规则式隐私守卫替换学生姓名，提供零成本 Mock 模式
- 多格式导出：PDF/DOCX/GIFT（Moodle）/QTI（Canvas）/Quizizz/Anki
- 确定性评估框架与回归基线用于比较模型与提示词

## 适用场景

- 根据我教过的课文生成课程标准对齐的测验和出口票
- 为不同阅读水平的学生生成分层测验变体和量规
- 把测验导出为 Moodle/Canvas 可导入的格式
- 在本地模型上离线使用，不把学生数据发给云端

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Open-source, privacy-first, language-model-assisted teaching platform for educators.**
> L5: QuizWeaver helps teachers generate curriculum-aligned quizzes, study materials, rubrics, and scaffolded variants — a
> L113: - **One way out** -- Every real model is reached through a single gateway on LiteLLM: Gemini, Claude, OpenAI, Vert

## 星数曲线

```mermaid
xychart-beta
    title "Robyn-Collie/QuizWeaver 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `be4a86fee312` · [字段定义](../../DATASET.md)*
