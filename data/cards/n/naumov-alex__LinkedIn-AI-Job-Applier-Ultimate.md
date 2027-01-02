# naumov-alex/LinkedIn-AI-Job-Applier-Ultimate

⭐ 193 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/naumov-alex/LinkedIn-AI-Job-Applier-Ultimate) · 个人维护

**面向求职者的 LinkedIn/Indeed 自动投递机器人，LLM 生成定制简历**

Python 编写的自动化求职机器人，通过 Patchright（Playwright 补丁版）操作 LinkedIn 与 Indeed 页面：解析用户简历、按职位生成定制简历、用 LLM 回答申请问题、统计职位技能需求，并通过 Telegram 发送运行报告。数据经 Microsoft Presidio 本地匿名化后再发送给 LLM 提供商。支持 Docker 运行、无头模式、24 小时定时任务与本地监控面板；README 提示站点 UI 变更可能导致功能失效。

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

- 支持 LinkedIn 与 Indeed 双平台自动投递，JOB_SITE 一键切换
- 发送前用 Microsoft Presidio 本地匿名化个人信息（部分场景除外）
- 支持 Gemini、OpenAI、Claude、Ollama、OpenRouter 等多个 LLM 提供商
- 本地 Web 监控面板与 Telegram 报告通知

## 适用场景

- 批量申请 LinkedIn/Indeed 上符合搜索条件的职位
- 按职位描述自动生成匹配度高的定制简历
- 统计目标岗位最热门的技能以调整简历
- 在服务器上以无头模式定时运行求职任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: 🤖 AI-powered bot that **auto-applies** to jobs on **LinkedIn** and **Indeed**. It parses your resume, generates tai
> L66: * **🤖 AI-Powered Resume Parsing:** Automatically parses your resume from a text file into a structured format using

## 星数曲线

```mermaid
xychart-beta
    title "naumov-alex/LinkedIn-AI-Job-Applier-Ultimate 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 186 --> 195
    line [187, 188, 189, 190, 191, 192, 193, 194, 193, 193]
```

2026-12-04 187 → 2027-01-02 193（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `32e5c62c74df` · [字段定义](../../DATASET.md)*
