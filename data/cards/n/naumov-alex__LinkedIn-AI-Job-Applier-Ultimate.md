# naumov-alex/LinkedIn-AI-Job-Applier-Ultimate

⭐ 192 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/naumov-alex/LinkedIn-AI-Job-Applier-Ultimate) · 个人维护

**求职者的 LinkedIn/Indeed 自动投递机器人**

基于浏览器自动化（Patchright/Playwright 补丁版）的求职机器人：解析用户简历，按职位生成定制简历，用 LLM 回答申请表问题，统计职位描述中的技能需求，并通过 Telegram 发送运行报告。支持 LinkedIn 与 Indeed 双平台，本地用 Microsoft Presidio 对简历做匿名化后再发送给 LLM 提供商（非 Easy Apply 职位不匿名化）。提供本地 Web 监控面板、LinkedIn 消息分类、自动加联系人等辅助工作流。作者声明站点 UI 变动可能导致功能随时失效；Indeed 因 CAPTCHA 与外跳链接限制自动化效果。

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

- LLM 定制简历生成与申请表问答，支持跳过信息不足的问题
- Microsoft Presidio 本地匿名化简历后再发给 LLM
- Patchright 浏览器自动化与 headless 模式，支持 Docker 部署
- 技能需求统计与 Telegram 报告、本地监控面板

## 适用场景

- 自动筛选并投递 LinkedIn 上的合适职位
- 按职位描述批量生成定制简历
- 统计目标岗位的高频技能以调整简历
- 手动浏览职位但让 AI 辅助填写申请表

## 场景标签

`浏览器自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L10: 🤖 AI-powered bot that **auto-applies** to jobs on **LinkedIn** and **Indeed**. It parses your resume, generates tai
> L55: * **🎯 Improved Intelligent Resume Generation:** Uses AI to tailor every generated resume to the current vacancy for

## 星数曲线

```mermaid
xychart-beta
    title "naumov-alex/LinkedIn-AI-Job-Applier-Ultimate 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 185 --> 193
    line [186, 187, 188, 189, 190, 191, 192, 192]
```

2026-11-20 186 → 2026-12-19 192（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `54d9f06a9ad9` · [字段定义](../../DATASET.md)*
