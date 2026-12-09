# TDK-99/SnapplAI

⭐ 39 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/TDK-99/SnapplAI) · 个人维护

**为求职者自动抓取 LinkedIn 职位并用 AI 评分匹配 CV 邮件推送**

四步自动化流水线：用 python-jobspy 按 user 设置抓取 LinkedIn 新职位；将每个职位描述发给 Gemini 提取结构化字段 JSON；再读取用户 CV（PDF）对每条职位打匹配分，JSON schema 中强制先写 analysis 再写 score；最后经 SMTP 把高分职位邮件发送给用户，附 Excel 与统计文本。Gemini 调用带指数退避重试和固定模型回退链。无中间数据库，全流程经内存中的 pandas DataFrame。部署方式含本地、Docker、GitHub Actions 定时运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四步流水线：抓取→Gemini 摘要→CV 匹配评分→SMTP 邮件投递
- 重试与回退机制：指数退避处理 429/500/503，固定模型链降级
- 无匹配时也发送邮件，附过滤统计与搜索优化建议
- 支持 GitHub Actions 定时运行，凭据以 repository secrets 配置

## 适用场景

- 自动监控 LinkedIn 新职位并第一时间收到匹配岗位邮件
- 用自己的 CV 让 AI 对职位逐条打分排序
- 通过 GitHub Actions 定时跑职位筛选流水线

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L27: **1. Scrape** → `job_scraper()` pulls fresh listings from LinkedIn based on your search settings (role, location, f
> L29: **2. Summarize** → `agentic_summarize()` sends each job description to Gemini, which extracts structured fields (ti
> L31: **3. Analyze** → `agentic_analyze()` reads your CV and scores each listing on how well it matches your profile. Cha

## 星数曲线

```mermaid
xychart-beta
    title "TDK-99/SnapplAI 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-21", "2026-11-28", "2026-12-09"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-11-10 36 → 2026-12-09 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c6c83d407731` · [字段定义](../../DATASET.md)*
