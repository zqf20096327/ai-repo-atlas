# sandeep-miriyala/job-finder

⭐ 19 · Rust · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/sandeep-miriyala/job-finder) · [官网](https://sandeep-miriyala.github.io/job-finder/) · 个人维护

**Rust 求职代理：定时搜索职位、评分并生成求职信**

一个运行在 GitHub Actions 上的 Rust 代理，每天四次通过 Groq 网络搜索在 LinkedIn、Naukri、Indeed、Glassdoor 等公开索引页面中查找职位，去重并过滤超过 10 天的旧帖；按 profile.json 中的技能以关键词加 Groq AI 打分并给出缺失技能，对 60 分以上职位生成求职信；结果发布为 GitHub Pages 上的 PWA 仪表盘，可离线安装并跟踪投递状态。申请由用户本人完成，代理不登录任何招聘网站。许可证为 CC BY-NC 4.0，非开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 定时运行，免费部署于 GitHub Pages
- Groq 网络搜索职位并按个人技能评分，附理由与缺失技能
- 为高分职位生成求职信/申请邮件
- 可安装 PWA 仪表盘，离线可用并跟踪投递状态

## 适用场景

- 每天自动汇总多个招聘网站的公开职位并按匹配度排序
- 为匹配度高的职位快速生成可发送的求职信
- 在浏览器中以看板方式跟踪申请、面试与 offer 状态

## 场景标签

`工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5: Four times a day (around 10 AM, 1 PM, 4 PM and 8 PM IST) a GitHub Action runs a **Rust** agent that:
> L9: 3. Scores every new job against your profile (keywords + Groq AI) with a reason and missing skills.
> L10: 4. Writes a **cover letter / application email** for the best new jobs (score 60+), and picks up a **recruiter emai

## 星数曲线

```mermaid
xychart-beta
    title "sandeep-miriyala/job-finder 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-17"]
    y-axis "stars" 16 --> 20
    line [17, 19, 19]
```

2026-12-14 17 → 2026-12-17 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `083f71cd2e9d` · [字段定义](../../DATASET.md)*
