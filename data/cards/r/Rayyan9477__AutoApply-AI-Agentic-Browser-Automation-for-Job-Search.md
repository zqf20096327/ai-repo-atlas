# Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search

⭐ 85 · Python · 推送 2026-12-21 · [GitHub](https://github.com/Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search) · 个人维护

**AI 求职助手：发现职位、ATS 打分并定制简历与求职信**

多租户求职应用：通过 Exa 语义搜索或手动录入发现职位，用 spaCy 驱动的 ATS 引擎给简历与职位打分，调用 AWS Bedrock 生成针对职位的简历与求职信（PDF/DOCX），以状态机管理申请流程并经 WebSocket 推送进度。v1 为邀请制，用户手动提交申请；浏览器自动投递引擎已构建但默认关闭，职位板爬取与会话导入在服务端禁用。部署以 Docker Compose 为主要路径，依赖 AWS Bedrock 凭证，LLM 用量设有用户与平台级月度上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ATS 多因子简历评分与关键词提取（spaCy en_core_web_sm）
- 基于 AWS Bedrock 的简历/求职信定制，渲染 PDF 与 DOCX
- 带状态机的申请流水线，WebSocket 实时进度与 Redis pub/sub
- LLM 用户/平台级月度支出上限（超限返回 HTTP 402）

## 适用场景

- 集中管理多个职位的申请进度与状态
- 针对具体职位描述生成定制简历和求职信
- 查看申请漏斗指标与 LLM 花费统计

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: AutoApply AI is a multi-tenant AI job-search copilot. It discovers job postings through Exa semantic search or manua
> L19: - **Resume and cover-letter tailoring:** LLM tailoring against a job description, rendered to PDF (WeasyPrint) and 
> L43: The backend is a FastAPI (Python 3.11) application with async SQLAlchemy 2.0, Pydantic v2, Alembic migrations (head

## 星数曲线

```mermaid
xychart-beta
    title "Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-22"]
    y-axis "stars" 79 --> 86
    line [80, 81, 82, 84, 85, 84, 85, 85]
```

2026-11-23 80 → 2026-12-22 85（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `da90ea813826` · [字段定义](../../DATASET.md)*
