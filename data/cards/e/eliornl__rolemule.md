# eliornl/rolemule

⭐ 39 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/eliornl/rolemule) · [官网](https://eliornl.github.io/rolemule/) · 个人维护

**自托管求职 AI 工具：粘贴职位即可产出分析与求职信**

自托管 Web 应用（FastAPI + TypeScript 前端）：粘贴职位描述或用 Chrome 扩展抓取职位后，五个 agent 依次完成职位分析、匹配评分、公司调研、求职信撰写与简历建议；另有四个按需 agent（面试准备、CV 迭代优化、限时模拟面试、联系招聘者草稿）和六个独立职业工具。面向求职者，数据存本地 SQLite，用户自带各家 API key（BYOK），提供 CLI、Docker 镜像与本地源码运行方式；无邮件找回密码，密码重置需实例操作者执行。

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

- 五 agent 自动流水线：职位分析→匹配评分→公司调研→求职信→简历建议
- 支持 9 家 AI 提供商 BYOK，含本地 Ollama（无需 key）
- Chrome 扩展一键分析职位页面或按 profile 填写申请表单
- CLI 客户端支持脚本化与 AI 助手（Cursor、Claude Code、Codex）集成

## 适用场景

- 把职位描述粘贴进面板，30 秒内拿到匹配评分和定制求职信
- 用 Chrome 扩展在任意招聘网站一键分析职位
- 用限时模拟面试练习 HR/经理轮问答并获得评分
- 用跟进邮件、薪资谈判脚本等工具处理求职各环节

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: RoleMule compresses that to under 30 seconds: paste a job description, upload a PDF / TXT / DOCX, or pull the posti
> L105: Each user picks a provider in **Settings → AI Setup** (`gemini`, `openai`, `anthropic`, `deepseek`, `glm`, `meta`,

## 星数曲线

```mermaid
xychart-beta
    title "eliornl/rolemule 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-19"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-20 38 → 2026-12-19 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `01e9dfe89c12` · [字段定义](../../DATASET.md)*
