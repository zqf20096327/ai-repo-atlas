# microsoft/Shiksha-Copilot

⭐ 10 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/microsoft/Shiksha-Copilot) · 组织维护

**面向教师的课程教案与教学内容 AI 生成助手**

微软研究院印度分部 VELLM 项目下的教育工具，教师选定课程、年级、科目与章节后，系统基于策展知识库生成教案、实例、类比、动手活动与测评题目，并导出为 DOCX/PPT/讲义。采用离线内容摄取与在线服务分离的模块化架构，含多源摄取管线（MinerU/SmolDocLing/OlmOCR）、向量/图/文档多存储 RAG、FastAPI 同步接口与 Durable Functions 异步编排。当前使用 GPT-4o 模型，定位为研究原型，需人工监督，主要测试英文内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按课程/年级/科目/章节定制生成教案与测评内容
- 多存储知识库（向量、图、文档）支撑 RAG 检索
- 生成内容可导出 DOCX、PowerPoint 与学生讲义
- 摄取管线含 MinerU/SmolDocLing/OlmOCR 三种文档处理引擎

## 适用场景

- 教师按教材章节快速生成对齐课程的教案
- 按教育蓝图格式生成多章节题库
- 教材内容问答与教育相关的自然语言查询
- 资源受限环境下降低备课时间

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **Shiksha Copilot** is a transformative educational tool developed under the **VELLM (Universal Empowerment with Lar
> L7: By allowing educators to select the exact curriculum, grade level, subject, and chapter they plan to teach, Shiksha 
> L14: Once teachers review and validate the generated content, the system automatically compiles it into user-friendly fo

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Shiksha-Copilot 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e9bfe7803bc3` · [字段定义](../../DATASET.md)*
