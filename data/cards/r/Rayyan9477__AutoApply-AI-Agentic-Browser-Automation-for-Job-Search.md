# Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search

⭐ 85 · Python · 推送 2026-12-15 · [GitHub](https://github.com/Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search) · 个人维护

**面向求职者的 AI 副驾：找职位、评分简历、生成定制申请材料**

多租户 FastAPI+React 应用（v1 邀请制）：通过 Exa 语义搜索查找真实职位，用 ATS 引擎按关键词/经验/教育多因子对简历评分，再以 LLM 针对职位描述定制简历与求职信并渲染为 PDF/DOCX，通过状态机流水线跟踪每份申请。浏览器自动投递（browser-use+Playwright）已构建并测试但在 v1 关闭，用户需自行提交；招聘板抓取与会话导入同样默认禁用。部署于 AWS，含每用户 $2、平台 $50 的月度 LLM 预算上限，超限返回 HTTP 402。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Exa 语义职位搜索（去重、每日配额）与手动粘贴添加职位
- ATS 多因子简历评分与 LLM 定制简历/求职信导出 PDF/DOCX
- 申请流水线状态机、漏斗分析、WebSocket 实时更新
- 每用户与平台级 LLM 预算控制及自评估 harness

## 适用场景

- 批量发现与自身背景匹配的职位并按 ATS 分数筛选
- 针对具体职位描述生成定制简历和求职信
- 集中跟踪所有投递从 pending 到 offer 的进展
- 控制每月 LLM 调用花费不超过预算

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: AutoApply AI is a multi-tenant **AI job-search copilot**. It finds real postings (Exa semantic search), scores your
> L22: - **Resume and cover-letter tailoring:** LLM tailoring against a job description, rendered to PDF and DOCX from tem
> L61: - **AI Engine:** AWS Bedrock via LiteLLM (default `bedrock/us.anthropic.claude-sonnet-4-6`), Bedrock Mantle OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 79 --> 86
    line [80, 81, 82, 84, 85, 84, 85, 85]
```

2026-11-17 80 → 2026-12-16 85（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b1fb9199c265` · [字段定义](../../DATASET.md)*
