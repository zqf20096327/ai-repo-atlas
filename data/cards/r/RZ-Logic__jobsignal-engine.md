# RZ-Logic/jobsignal-engine

⭐ 10 · Python · MIT · 推送 2026-04-29 · [GitHub](https://github.com/RZ-Logic/jobsignal-engine) · [官网](https://velocyt.ca/) · 个人维护

**给求职者的自主求职流水线：定时扫描职位并打分、改简历、备面试**

基于 n8n 工作流编排与 Airtable 数据库构建的求职流水线：每日定时扫描 139 家公司招聘页（Greenhouse/Ashby/Lever API，自托管可加 JobSpy 抓取 LinkedIn/Indeed），对职位做 1-10 分 AI 匹配评分，生成面试准备题与 STAR 回答，按 JD 改写简历并输出 DOCX，附带邮件提醒、每日摘要与每周自动归档。需自备 Airtable 账号、n8n 实例与 AI provider，README 称默认评分逻辑面向技术岗位。MIT 许可。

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

- 每日定时扫描 139+ 公司招聘页并去重入流水线
- AI 职位评分（1-10 分含理由）与 15 题面试准备 + 5 个 STAR 回答
- 按 JD 改写简历并经 Python sidecar 输出 DOCX
- 支持 GPT-5 mini、Gemma 4、LM Studio、Ollama、OpenRouter 等 OpenAI 兼容模型

## 适用场景

- 技术岗位求职时自动发现并筛选新职位
- 针对高匹配职位自动生成面试准备材料
- 用流水线和看板管理求职进度而非电子表格

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  JobSignal treats your job search like a sales pipeline — it finds roles, scores them, tailors your CV, and preps yo
> L105: |**Bring your own AI**|GPT-5 mini, Gemma 4 (free), LM Studio, Ollama, OpenRouter — one credential swap|✅|
> L190: |Orchestration|n8n (self-hosted, Cloud, or Desktop)|

## 星数曲线

```mermaid
xychart-beta
    title "RZ-Logic/jobsignal-engine 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-22 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `920e4fc392e0` · [字段定义](../../DATASET.md)*
