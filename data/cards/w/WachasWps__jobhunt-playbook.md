# WachasWps/jobhunt-playbook

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/WachasWps/jobhunt-playbook) · 个人维护

**由编码 Agent 执行的求职流程手册，覆盖投递全程**

一套供 Claude Code 或 Codex 运行的求职系统：Agent 找新职位、按 JD 定制单页简历、起草表格回答并在用户 Chrome 中预填、撰写经验证收件人的冷邮件；用户逐项检查、解验证码后手动提交。核心机制是 fact guard：简历中每个数字与技能必须可追溯到用户 factsheet，否则被拦截；另有写作 lint 过滤劝退用语。要求 Python 3.9+、Node 18+、Chrome 与 poppler，个人资料文件通过 gitignore 保持私有。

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

- fact guard 拦截 factsheet 不支持的数字与技能（含 JD-only 词条检测）
- Agent 预填真实 Chrome 表单，提交/发送由用户手动完成
- 来源管道覆盖公共 ATS API、HN、YC、LinkedIn（经 Apify）与 Telegram
- 冷邮件每日上限 15-20 封且仅发给已验证地址

## 适用场景

- 让编码 Agent 代理执行每日求职循环并保持人工把关
- 为每个 JD 定制单页简历并自动核验内容真实性
- 管理投递与冷邮件跟进的 CSV 记录与到期提醒

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **A job-hunt system your coding agent runs, and you stay in charge of.** Open it in Claude Code or Codex and say "ru
> L17: The difference from "AI applies to 500 jobs for you": **nothing goes out that is not true, and nothing goes out wit

## 星数曲线

```mermaid
xychart-beta
    title "WachasWps/jobhunt-playbook 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d8c310926603` · [字段定义](../../DATASET.md)*
