# Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search

⭐ 82 · Python · 推送 2026-11-29 · [GitHub](https://github.com/Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search) · 个人维护

**AI Agent 化的求职自动化平台：找职位、改简历、自动投递**

多租户 FastAPI + React 平台，覆盖求职全流程：从 LinkedIn/Indeed/Glassdoor/Exa 抓取职位并去重，TF-IDF 关键词重叠做 ATS 打分，LLM 按职位描述定制简历与求职信并输出 HTML/PDF/DOCX，用 browser-use + Playwright 执行表单提交（默认模拟模式），带审批状态机、人工介入处理验证码/2FA、月度 LLM 预算上限与 LLM 评审自诊断。LLM 通过 LiteLLM 走 AWS Bedrock，含 Claude/Gemma 回退链。需配置 AWS 凭证与 Docker/Redis/PostgreSQL 或 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台职位发现：LinkedIn/Indeed/Glassdoor/Exa 语义搜索，异步去重入库
- LLM 动态简历/求职信定制，输出 HTML/PDF/DOCX，附 ATS 多因子打分
- browser-use + Playwright 代理式表单提交，默认 simulated 模式不实际投递
- LLM Judge 评估装置、逐用户技能蒸馏与 6 小时滚动异常检测

## 适用场景

- 批量发现匹配职位并自动打分排序
- 针对具体 JD 生成定制简历和求职信
- 在 review 模式下人工审批后由浏览器代理代为提交申请
- 追踪投递漏斗、面试转化与 LLM 花费预算

## 场景标签

`浏览器自动化` `AI 写作` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L10: AutoApply AI is an enterprise-grade, multi-tenant agentic platform that automates and manages the modern job search
> L16: - **Dynamic Resume & Cover Letter Tailoring:** LLM-powered tailoring targeting specific job descriptions, generatin
> L39: - **AI Engine:** AWS Bedrock via LiteLLM (default `bedrock/us.anthropic.claude-sonnet-4-6`), Bedrock Mantle OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Rayyan9477/AutoApply-AI-Agentic-Browser-Automation-for-Job-Search 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-25", "2026-11-26", "2026-12-01"]
    y-axis "stars" 74 --> 83
    line [77, 78, 79, 75, 79, 80, 81, 82, 82]
```

2026-10-29 77 → 2026-12-01 82（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bb939016a158` · [字段定义](../../DATASET.md)*
