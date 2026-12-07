# micz/ThunderAI

⭐ 380 · JavaScript · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/micz/ThunderAI) · [官网](https://micz.it/thunderbird-addon-thunderai/) · 个人维护 · 中文 README

**Thunderbird 邮件客户端的 AI 增强扩展**

一个 Thunderbird 扩展（Add-on），将 AI 能力接入邮箱：支持回复、校对、改写、摘要、翻译、打标签、分类邮件，并可将邮件转为日历事件或任务。可接入 ChatGPT、OpenAI API、Google Gemini、Claude API 等云服务，也可通过 Ollama 或任何 OpenAI 兼容服务器本地运行。支持自定义提示词与数据占位符，提供自动打标签、垃圾邮件过滤、自动摘要、自动翻译等 API 集成功能，并支持 Thunderbird 企业策略部署。需 Thunderbird 140.0+，GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 邮件动作：回复/校对/改写/摘要/翻译/打标签/分类/提取日历事件与任务
- 接入云服务（ChatGPT/OpenAI/Gemini/Claude）或本地运行（Ollama/OpenAI 兼容服务器）
- 自动处理：自动打标签、垃圾邮件过滤、自动摘要、自动翻译
- 支持 Thunderbird Enterprise Policies 与 policies.json 企业部署

## 适用场景

- 在 Thunderbird 中用 AI 撰写和润色邮件回复
- 自动为收件邮件打标签、过滤垃圾邮件
- 将邮件内容提取为日历事件或任务
- 企业环境通过 policies.json 统一配置 AI 连接与提示词

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: ThunderAI is a Thunderbird add-on that brings AI directly into your mailbox: analyse, write, correct, translate, su
> L14: You can connect it to a **cloud provider** (ChatGPT, OpenAI, Google Gemini, Claude) or keep everything **local** wi
> L86: |**Ollama**|optional|Runs fully locally: model, context size, temperature, reasoning level, system prompt, keep mod

## 星数曲线

```mermaid
xychart-beta
    title "micz/ThunderAI 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 360 --> 381
    line [361, 368, 370, 371, 372, 371, 372, 371, 373, 374, 375, 376, 377, 379, 380]
```

2026-11-07 361 → 2026-12-07 380（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `82e3d5244974` · [字段定义](../../DATASET.md)*
