# OmarAmir2001/clinic-assistant

⭐ 3 · Python · 推送 2026-12-08 · [GitHub](https://github.com/OmarAmir2001/clinic-assistant) · 个人维护

**AI 工程课程的诊所预约助手教学项目（阿拉伯语/英语）**

为 AI Engineering with Python 课程逐 session 构建的教学原型，以虚构的 Nile Family Clinic 为例：FastAPI + PostgreSQL/pgvector 后端，混合检索（E5 嵌入+全文搜索 RRF 融合+重排序）、带引用的有据回答、工具调用 agent（预约需用户确认后执行）、Streamlit 流式聊天界面。按 session 分支组织，main 为最新 session；明确声明是教育原型而非医疗系统。运行需 Python 3.13、uv、Docker 及自备 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个 session 对应 10 个分支，每 session 递进式构建（API、文档摄取、检索、agent、流式 UI）
- 混合检索：multilingual-e5-small 嵌入+PostgreSQL 全文搜索经 RRF 融合，bge-reranker-v2-m3 重排序
- 工具调用 agent 含 6 个工具，变更操作需患者确认后执行；行锁+幂等键防重复预约
- 回答带来源引用块，无据可依时回答“不知道”

## 适用场景

- 作为 AI 工程课程学员逐 session 跟学 RAG 与 agent 构建
- 参考用 FastAPI+pgvector 搭建带引用的有据问答流程
- 通过 labs/trace.py 逐步回放对话排查 agent 出错环节

## 场景标签

`RAG` `教程课程` · 领域:知识与检索

## 证据(README 行号)

> L10:  Lab code for AI Engineering with Python, Program 1
> L11:  Training Unit · Higher Institute for Computer Science and Information Systems
> L60: Each session continues from the one before it. `main` always holds the latest session.

## 星数曲线

```mermaid
xychart-beta
    title "OmarAmir2001/clinic-assistant 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `9ec15f51f0f9` · [字段定义](../../DATASET.md)*
