# nocobase/NocoSupport

⭐ 44 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/nocobase/NocoSupport) · [官网](https://www.nocobase.com/solution-support) · 组织维护 · 中文 README

**开源 B2B 客服工单系统，AI agent 分诊、调查并起草回复**

基于 NocoBase 构建的 B2B 客户支持工单系统，工单来自邮件（Gmail/IMAP/SMTP）、客户门户、网页表单、API 及 Slack、Discord、Teams、WhatsApp、飞书、微信客服等渠道，汇总到同一时间线。AI agent 对新工单打标签、定优先级、按规则分派，读取知识库与相似工单后留下带来源的调查笔记，并起草引用文章的回复（人工发送前不外发）。含 SLA 服务目录、审批任务、帮助中心与知识缺口统计，AI 模型需自行在系统设置中配置，其余功能无模型也可用。支持 Docker 一键安装或 Node.js 24 + pnpm 源码部署，12 种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多渠道工单汇总到同一时间线（邮件、门户、API、Slack/Discord/Teams/WhatsApp/飞书/微信）
- AI agent 自动分诊、调查并起草带引用来源的回复，人工确认后发送
- SLA 服务目录按公司服务条款设定响应与解决时限并提前预警
- 自托管部署，模型可选 DeepSeek、OpenAI、Claude、Gemini、Qwen

## 适用场景

- 为企业客户提供多渠道客服工单管理
- 用 AI agent 减轻工单分诊与回复起草工作
- 按客户合同设置 SLA 时限并跟踪违约预警
- 自托管搭建对外帮助中心与知识库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L12: NocoSupport is an open-source customer support system for companies whose customers are businesses, built on NocoBa
> L27: - **Self-hosted.** Your data stays on your servers, with the models of your choice: DeepSeek, OpenAI, Claude, Gemin
> L83: Add a model service with its key in **System settings → AI → Models**, such as DeepSeek, OpenAI, Claude, Gemini or 

## 星数曲线

```mermaid
xychart-beta
    title "nocobase/NocoSupport 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 46
    line [21, 37, 44, 44]
```

2026-12-30 21 → 2027-01-02 44（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `813f7c1f7cf4` · [字段定义](../../DATASET.md)*
